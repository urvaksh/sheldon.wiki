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
| comparator | Class<? extends Comparator<?>> | The comparator that is used to compare instances of the class this annotation is placed upon* |
| comparatorFields | @AuditComparator  | Defines a the set of fields in the class that should be used to create a dynamic comparator to compare instances of the class this annotation is placed upon |
```Java
@Auditable(name = "Missy Cooper", comparatorFields = @AuditComparator({ "dnaSeq" }))
public class MissyCooper {
	...
}
```

## @AuditComparator   

| Property | Type | Description |
| -------- | ---- | ----------- |
| value | String[] | List of field names that constitute the class's identity and need to be a part of the Dynamically created Comparator |
```Java
@AuditComparator("dnaSeq")
```

## @AuditField   

| Property | Type | Description |
| -------- | ---- | ----------- |
| fieldName | String | The name of the field as you want it to appear in the Audit Path |
| comparator | Class<? extends Comparator<?>> | The comparator that is used to compare instances of the class this annotation is placed upon** |
| comparatorFields | @AuditComparator  | Defines a the set of fields in the class that should be used to create a dynamic comparator to compare instances of the class this annotation is placed upon |
| groups | String[] | Defines the groups for this field. The framework can allow dirty checking for certain groups, if the group is in this list, it will be reported, otherwise it will be skipped |
```Java
@AuditField(fieldName = "Sibling", comparatorFields = @AuditComparator("iq"), groups = "exceptional")
private SheldonCooper twin;
```

## @AuditableList    

| Property | Type | Description |
| -------- | ---- | ----------- |
| comparator | Class<? extends Comparator<?>> | Defines a comparator for the class* |
| comparator | Class<? extends Comparator<?>> | The comparator that is used to compare instances of the class this annotation is placed upon** |
| comparatorFields | @AuditComparator  | Defines a the set of fields in the class that should be used to create a dynamic comparator to compare instances of the class this annotation is placed upon |
| listConverter | Class<? extends ListConverter> | The class that defines a ListConverter - A ListConverter must return a List so if a Map has to be dirty checked, the Map could be converted into a list (key order must be maintained) and returned |
| groups | String[] | Defines the groups for this field. The framework can allow dirty checking for certain groups, if the group is in this list, it will be reported, otherwise it will be skipped |
```Java
@AuditableList(groups = {"standard","mischievous"}, comparatorFields = @AuditComparator("id"))
private List<Child> children = new ArrayList<Child>();
```

\* Please read the section on [Comparators](Comparators) for more details.
