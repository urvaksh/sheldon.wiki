# Comparators and Comparator Precedence

## Comparator as a better equals
The Sheldon framework uses Comparators because they not only help in determining equality, but also help the framework optimize the performance of the dirty checking.   
The concept is simple, if you have 2 lists and are required to find pairs of items with matching keys with only equals, it would take O(n<sup>2</sup>)<sup>*</sup> while if we were to sort the keys in O(n logn) time, we could perform a sequential search, drastically reducing our complexity for any lists larger than 10 items.   
><sup>*</sup>Actually it would take N<sup>2</sup>/2 comparisons, but that's the O notation for you.    
>If you fear that the cost (Merge Sort is about 6NlogN+N) is too much for small lists compared to N<sup>2</sup>/2, rest assured this wont be the case as Java internally uses Insertion Sort for lists small Lists meaning your cost is at worst N<sup>2</sup>/2+N  

## DynamicComparator to reduce code and provide a better API
While the framework expects Comparator classes, writing these classes for every entity or list is a huge pain, so the framework takes a declarative approach and lets the user define the fields that have to be compared using the @AuditComparator annotation.   The contents of this annotation are read by the framework which then creates a DynamicComparator using those fields.
```Java
//Without a Dynamic comparator, a comparator class would need to be declared and provided
@Auditable(name = "Parent", comparator=MyEntityComparator.class)

//With the Dynamic comparator, only the fields (which themselves should be Comparable) can be declared in @AuditComparator
@Auditable(name = "Parent", comparatorFields = @AuditComparator({ "sample1", "sample2" }))
```

Sample Comparator that would be equal to the DynamicComparator
```Java
public class MyEntityComparator implements Comparator<Parent> {

	public int compare(Parent o1, Parent o2) {
		int firstCompare = o1.getSample1().compareTo(o2.getSample1());
		if (firstCompare==0){
			return 0;
		}
		return o1.getSample2().compareTo(o2.getSample2());
	}
}
```

## Comparator Precedence
When looking for a Comparator to compare Objects, the following precedence is used
1. If the @AuditableList annotation has the property comparatorFields()   
  Then : Create a DynamicComparator with those fields.   
2. If @AuditableList has a comparator()   
  Then : Use that comparator.   
3. If @AuditField has comparatorFields()   
  Then : Create a DynamicComparator with those fields   
4. If @Auditable has a comparator()   
  Then : Use that comparator.   
5. Create a new DynamicComparator with all the fields marked with @AuditField   

The reason that @AuditableList is given priority over @Auditable is to allow different owning entity, to define different comparators for the same child entity.
```Java
//By default, if not comparators are provided, will compare by id
@Auditable(name="Holder", comparatorFields = @AuditComparator("id"))
class Holder {
  private String id, field1, field2;  
}
@Auditable(name="Demo")
class Demo {

  //In this case will compare by field1 (ignoring id)
  @AuditableList(comparatorFields = @AuditComparator("field1"))
  private List<Holder> baseHolders;

  //In this case will compare by field2 (ignoring id)
  @AuditableList(comparatorFields = @AuditComparator("field2"))
  private List<Holder> secondHolders;

}
```
