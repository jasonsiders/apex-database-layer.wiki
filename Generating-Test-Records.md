If you've made it this far, by now you know the benefits of mocking database operations in Apex unit tests. If not, give this a read: [Why Mock Database Operations?](./Why-Mock-Database-Operations%3F).

In a typical Apex codebase that does _not_ mock database operations, test classes consume a significant amount of resources by _merely setting up records_ to be in a condition suitable for each test. Oftentimes, this is more resource-intensive than the code to be tested itself!

This problem is especially relevant the farther down the Salesforce data model you go. Consider the resources it takes to create an `OpportunityContactRole`, for instance:

1. Create an Account
2. Create a Contact, related to the Account
3. Create an Opportunity, related to the Account
4. Create an OpportunityContactRole, related to the Contact & Opportunity

That's _4 DML statements_ just to get a single test record! Depending on the production code you're testing, or if the data was created in a `@TestSetup` method, you may also need at least _1 SOQL_ query to retrieve that data, as well as potentially additional DML statements to fine-tune the test records for each test method. 

---

## The Problem: Mocking Pitfalls
The `OpportunityContactRole` example is a perfect example of the need for mock database operations - and yet, it's also a reason why many Salesforce developers struggle to get their heads around the concept of mocking. 

Without interacting with the database, it's _impossible_ to construct an object like `OpportunityContactRole` - at least one that could be useful in tests!

```java
OpportunityContactRole contactRole = new OpportunityContactRole();
// Can't set 'ContactId', without creating a Contact first...
// Can't set 'Id', without inserting the OpportunityContactRole...
// Can't set 'OpportunityId', without creating an Opportunity first...
// Oh, at least we can set the 'Role' picklist! ¯\_(ツ)_/¯
contactRole.Role = 'Primary Contact';
```

---

## The Solution: `MockRecord`

The [`MockRecord`](./The-MockRecord-Class) class is a _flexible SObject constructor_. Use it to easily generate records to be used in your tests without using DML or SOQL.

`MockRecord` can can many things that are otherwise impossible without directly interacting with the Salesforce database via DML and/or SOQL:

- Create a record with an `Id`
- Create a record with a specific _formula field_ value.
- Create a record with a specific _system field_ value, like `CreatedDate`.
- Create a record that includes parent (or grandparent, great-grandparent, etc.) relationships, like `Account.Owner.Name`.
- Create a record that includes child (or grandchild, great-grandchild, etc.) relationships, like `Account.Opportunities`.

Keeping with our example above, here's how you would create an OpportunityContactRole with `MockRecord`:

```java
Contact con = (Contact) new MockRecord(Contact.SObjectType)?.withId()?.toSobject();
Opportunity opp = (Opportunity) new MockRecord(Opportunity.SObjectType)?.withId()?.toSObject();
OpportunityContactRole contactRole = (OpportunityContactRole) new MockRecord(OpportunityContactRole.SObjectType)
  ?.setField(OpportunityContactRole.ContactId, con?.Id)
  ?.setField(OpportunityContactRole.OpportunityId, opp?.Id)
  ?.setField(OpportunityContactRole.Role, 'Primary Contact')
  ?.withId()
  ?.toSObject();
```

Creating this OpportunityContactRole takes anywhere from _2-6 milliseconds_ - a fraction of a fraction of what it would take using DML and SOQL!

The resulting SObject can be used anywhere in apex tests that employ mocks, as shown below. 

```java
@IsTest
static void someTest() {
  DatabaseLayer.useMocks(); 
  // Assume this method generates the mock OpportunityContactRole from our last example:
  OpportunityContactRole contactRole = MyTest.initMockContactRole();
  // Inject the contact role in a query:
  List<OpportunityContactRole> contactRoles = new List<OpportunityContactRole>{ contactRole });
  MockSoql.setGlobalMock().withResults(contactRoles);

  Test.startTest();
  // Pass the contact role to a class for processing:
  new SomeClass().process(contactRoles);
  Test.stopTest();

  // Assume that the above class updates the contact role's Opportunity's Stage to "Closed Won":
  Assert.isTrue(DatabaseLayer.UPDATED.wasProcessed(contactRole?.OpportunityId), 'Opp was not updated');
  Opportunity opp = (Opportunity) DatabaseLayer.UPDATED.get(contactRole?.OpportunityId);
  Assert.areEqual('Closed Won', opp?.StageName, 'Opportunity is not Closed Won');
}
```

Here's a more advanced example that generates an Opportunity with both parent and child relationships, formula fields, and system-level fields:

```java
User owner = (User) new MockRecord(User.SObjectType)?.withId()?.toSObject();
Account acc = (Account) new MockRecord(Account.SObjectType)
  ?.setLookup(Account.OwnerId, owner)
  ?.withId()
  ?.toSObject();
Contact con = (Contact) new MockRecord(Contact.SObjectType)?.withId()?.toSObject();
// Note: We don't have to cast the MockRecord back to a concrete SObject right away
// This can be useful for setting some fields that we'll need to reference on child records later on:
MockRecord mockOpp = new MockRecord(Opportunity.SObjectType)?.withId();
OpportunityContactRole contactRole = (OpportunityContactRole) new MockRecord(OpportunityContactRole.SObjectType) 
  ?.setField(OpportunityContactRole.ContactId, con?.Id)
  ?.setField(OpportunityContactRole.OpportunityId, mockOpp?.get(Opportunity.Id))
  ?.setField(OpportunityContactRole.Role, 'Primary Contact')
  ?.withId()
  ?.toSObject();
List<OpportunityContactRole> contactRoles = new List<OpportunityContactRole>{ contactRole };
Opportunity opp = (Opportunity) mockOpp
  ?.setField(Opportunity.CreatedDate, DateTime.now().addDays(-7))
  ?.setField(Opportunity.SomeFormulaCheckbox__c, true)
  ?.setLookup(Opportunity.AccountId, acc)
  ?.setRelatedList(OpportunityContactRole.OpportunityId, contactRoles)
  ?.toSObject();
```

Here's the resulting Opportunity, via JSON:
```json
{
  "attributes": {
    "type": "Opportunity",
    "url": "/services/data/v64.0/sobjects/Opportunity/006000000000000003"
  },
  "Account": {
    "attributes": {
      "type": "Account",
      "url": "/services/data/v64.0/sobjects/Account/001000000000000001"
    },
    "Owner": {
      "attributes": {
        "type": "User",
        "url": "/services/data/v64.0/sobjects/User/005000000000000000"
      },
      "Id": "005000000000000000"
    },
    "OwnerId": "005000000000000000",
    "Id": "001000000000000001"
  },
  "AccountId": "001000000000000001",
  "CreatedDate": "2025-06-26T14:32:49.653+0000",
  "OpportunityContactRoles": {
    "totalSize": 1,
    "done": true,
    "records": [
      {
        "attributes": {
          "type": "OpportunityContactRole",
          "url": "/services/data/v64.0/sobjects/OpportunityContactRole/00K000000000000004"
        },
        "Role": "Primary Contact",
        "OpportunityId": "006000000000000003",
        "Id": "00K000000000000004",
        "ContactId": "003000000000000002"
      }
    ]
  },
  "Id": "006000000000000003",
  "SomeFormulaCheckbox__c": true
}
```