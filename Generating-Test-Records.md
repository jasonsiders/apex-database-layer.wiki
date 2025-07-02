⚠️ TODO!

## Mocking Records

Use the [`MockRecord`](./The-MockRecord-Class) class to easily generate records to be used in your tests. This acts as a _flexible SObject constructor_.

Most importantly, `MockRecord` can be leveraged to do many things that are otherwise impossible without directly interacting with the Salesforce database, via DML and/or SOQL:

- Create a record with an `Id`
- Create a record with a specific _formula field_ value.
- Create a record with a specific _system field_ value, like `CreatedDate`.
- Create a record that includes parent (or grandparent, great-grandparent, etc.) relationships, like `Account.Owner.Name`.
- Create a record that includes child (or grandchild, great-grandchild, etc.) relationships, like `Account.Opportunities`.

Here's an example of a record that does all of the above. Without `MockRecord` you'd need at least _5 DML Statements_ and at least _1 SOQL Query_ to build this SObject:

```
User user = (User) new MockRecord(User.SObjectType)?.withId()?.toSObject();
Account account = (Account) new MockRecord(Account.SObjectType)
  ?.setField(Account.OwnerId, user?.Id)
  ?.withId()
  ?.toSObject();
Contact contact = new MockRecord(Contact.SObjectType)
  ?.setField(Contact.AccountId, account?.Id)
  ?.withId()
  ?.toSObject();
OpportunityContactRole contactRole = new MockRecord(OpportunityContactRole.SObjectType)
  ?.setField(OpportunityContactRole.ContactId, contact?.Id)
  ?.withId()
  ?.toSObject();
Oppportunity opp = (Opportunity) new MockRecord(Opportunity.SObjectType)
  ?.setField(Opportunity.CreatedDate, DateTime.now().addDays(-10))
  ?.setField(Opportunity.SomeFormulaCheckbox__c, true)
  ?.setLookup(Opportunity.AccountId, account)
  ?.setRelatedList(OpportunityContactRole.OpportunityId, new List<OpportunityContactRole>{ role })
  ?.withId()
  ?.toSObject();
```

Now that we've built an SObject, we can use it in our apex tests, provided that we're mocking the Salesforce database via `DatabaseLayer.useMocks()`:

```java
@IsTest
static void someTest() {
  DatabaseLayer.useMocks(); 
  // Assume this method generates the mock Opportunity from our last example:
  Opportunity opp = MyTest.initMockOpportunity();
  // Inject the Opportunity in a query:
  List<Opportunity> opps = new List<Opportunity>{ opp });
  MockSoql.setGlobalMock().withResults(opps);

  Test.startTest();
  // Pass the Opportunity to a class for processing:
  new SomeClass().process(opps);
  Test.stopTest();

  // Assume that the above class queries for certain fields on the Opportunity, 
  // and then updates its `OwnerId` to match the `Account.OwnerId`:
  Assert.isTrue(DatabaseLayer.UPDATED.wasProcessed(opp), 'Opp was not updated');
  Opportunity updatedOpp = DatabaseLayer.UPDATED.get(opp);
  Assert.areEqual(opp?.Account?.OwnerId, updatedOpp?.OwnerId, 'Owner was not updated');
}
```