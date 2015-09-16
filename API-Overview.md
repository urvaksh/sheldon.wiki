# API Overview   
The basic API to use Sheldon is covered by 4 Annotations and a class that performs the dirty checking   

| Annotation/Class | Description                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| @Auditable       | Annotation must be placed on all classes that the framework is expected to dirty check                   |
| @AuditComparator | Is a special annotation that can be used if developers do not wish to provide a comparator for the class |
| @AuditField      | Annotation must be placed on each field that needs to be dirty checked.                                  |
| @AuditableList   | Annotation must be place on every List that needs to be dirty checked                                    |
| AuditChecker     | The entry-point for the framework                                                                        |

## @Auditable   

| Property | Type | Description |
| -------- | ---- | ----------- |
| name | String | The name of the Object as you want it to appear in the Audit Path |
| comparator | Class<? extends Comparator<?>> | Defines a comparator for the class* |
| comparatorFields | @AuditComparator  | Defines a the set of fields in the class that should be used to create a dynamic comparator for the class* |
```Java
@Auditable(name = "Missy Cooper", comparatorFields = @AuditComparator({ "dnaSeq" }))
public class MissyCooper {
	...
}
```
\* You need to define one of the two comparators. The framework uses comparators over a any sort of equality so that when there are multiple records in a list, sorting and comparing ordered pairs is far more efficient O(nlogn) than comparing all the reords to each other O(n<sup>2</sup>).

## @AuditComparator   

| Property | Type | Description |
| -------- | ---- | ----------- |
| value | String[] | List of field names that constitute the class's identity and need to be a part of the Dynamically created comparator |
```Java
@AuditComparator("dnaSeq")
```

## @AuditField   

| Property | Type | Description |
| -------- | ---- | ----------- |
| fieldName | String | The name of the field as you want it to appear in the Audit Path |
| comparator | Class<? extends Comparator<?>> | Defines a comparator for the class* |
| comparatorFields | @AuditComparator  | Defines a the set of fields in the class that should be used to create a dynamic comparator for the class* |
| groups | String[] | Defines the groups for this field. The framework can allow dirty checking for certain groups, if the group is in this list, it will be reported, otherwise it will be skipped |
\* You need to define one of the two comparators.
```Java
@AuditField(fieldName = "Sibling", comparatorFields = @AuditComparator("iq"), groups = "exceptional")
private SheldonCooper twin;
```

## @AuditableList    

| Property | Type | Description |
| -------- | ---- | ----------- |
| comparator | Class<? extends Comparator<?>> | Defines a comparator for the class* |
| comparatorFields | @AuditComparator  | Defines a the set of fields in the class that should be used to create a dynamic comparator for the class* |
| listConverter | Class<? extends ListConverter> | The class that defines a ListConverter - A ListConverter must return a List so if a Map hs to be dirty checked, the Map could be converted into a list (key order must be maintained) and returned |
| groups | String[] | Defines the groups for this field. The framework can allow dirty checking for certain groups, if the group is in this list, it will be reported, otherwise it will be skipped |
\* You need to define one of the two comparators.
```Java
@AuditableList(groups = {"standard","mischievous"}, comparatorFields = @AuditComparator("id"))
private List<Child> children = new ArrayList<Child>();
```