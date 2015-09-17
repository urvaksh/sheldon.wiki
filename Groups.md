# Groups

## Grouping sets of checks
Sheldon allows grouping of @Auditable fields by using simple String keys. This is useful when the same Entity needs to be dirty checked for different reasons.

Take the introductory example:
 ```Java
 @Auditable(name = "Missy Cooper", comparatorFields = @AuditComparator({ "dnaSeq" }))
public class MissyCooper {

    //Used as the identifier of this record, hence added in @AuditComparator
    private DnaSequence dnaSeq;

        //This field is dirty checked automatically
    @AuditField(fieldName = "Last Name", groups = {"matrimony","standard"})
    private String lastName;

    //Unlikely to change hence not Audited
    private String firstName;

        //It works on component objects.
    //Because Missy keeps tabs on Sheldon and tattles to her mom
    //And SheldonCooper is a singleton class with a one of a kind IQ!
    @AuditField(fieldName = "Sibling", comparatorFields = @AuditComparator("iq"), groups = "exceptional")
    private SheldonCooper twin;

    //We don't care about him, so not annotation
    private Person brother;

        //And on Iterables
    @AuditableList(groups = {"standard","mischievous"}, comparatorFields = @AuditComparator("id"))
    private List<Child> children = new ArrayList<Child>();

}
 ```
 We have 4 groups : matrimony, exceptional, mischievous and standard.

 The following code will simply note all the changes
 ```Java
 AuditChecker checker = new AuditChecker<MissyCooper>();
//Detects all the changes since no groups are specified
List<AuditChangeEntry> changes = checker.checkObjects(oldMissy, newMissy);
 ```
 Now lets say Howard simply wants to know when Missy gets married (and assumes that she changes her last name instantly), he really has no interest in all the other flags, just the one labeled matrimony, his AuditChecker would be set up as follows:
 ```Java
 AuditChecker checker = new AuditChecker<MissyCooper>();
//Detects all the changes since no groups are specified
List<AuditChangeEntry> changes = checker.checkObjects(oldMissy, newMissy, "matrimony");
 ```

 Meanwhile others may want to keep tabs on the groups "mischievous" and "exceptional"
 ```Java
 AuditChecker checker = new AuditChecker<MissyCooper>();
//Detects all the changes since no groups are specified
List<AuditChangeEntry> changes = checker.checkObjects(oldMissy, newMissy, "mischievous", "exceptional");
 ```

## Inheritance of Groups
When dealing with Lists, you may choose to inherit groups (default behaviour), or to match groups exactly (without inheritance)

```Java
@Auditable(name = "Child", comparatorFields = @AuditComparator("id"))
public class Child {

	private Long id;

	@AuditField(fieldName = "fld1")
	private String fld1;

	@AuditField(fieldName = "fld2", groups = "wacky")
	private String fld2;
}
```
Continuing from the previous example, if fld2 changed in one of the Child entities in the children list:

| Field | Group | With Inheritance | Without Inheritance |
| ----- | ----- | ---------------- | -------------------- |
| fld1 | standard | reported (inherited from parent) | not reported (not inherited) |
| fld2 | standard | reported (inherited from parent) | not reported (not inherited) |
| fld2 | wacky | reported (local group)  | reported (local group) |

Note: Children were marked with the groups standard and mischievous, for inheritance here you can replace one with the other

#### How to enable/disable group inheritance
For custom inheritance configuration of groups, the GroupConfiguration object needs to be used.   
The GroupConfiguration constructor takes as it's first parameter the inheritance flag followed by a list of groups
```Java
// Enable inheriatnce
GroupConfiguration gc = new GroupConfiguration(true, "standard", "wacky");
// Disable inheriatnce
GroupConfiguration gc = new GroupConfiguration(false, "standard", "wacky");

//Then just pass it to AuditChecker
List<AuditChangeEntry> changes = checker.checkObjects(oldMissy, newMissy, gc);
```
