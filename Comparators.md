# Comparators and Comparator Precedence

## Comparator as a better equals
The Sheldon framework uses Comparators because they not only help in determining equality, but also help the framework optimmize the performance of the dirty checking.   
The concept is simple, if you have 2 lists and are required to find pairs of items with matching keys with only equals, it would take O(n<sup>2</sup>) while if we were to sort the keys in O(n logn) time, we could perform a sequential search, drastically reducing our complexity for any lists larger than 10 items.   
\* Actually it would take n<sup>2</sup>/2 comparisons, but that's the O notation for you.

## DynamicComparator to reduce code and provide a better API
While the framework expects Comparator classes, writing these classes for every entity or list is a huge pain, so the framework takes a declarative approach and lets the user define the fields that haae to be compared using the @AuditComparator annotation.   The contents of this annotation are read by the framework which then creates a DynamicComparator using those fields.

## Comparator Precedence
1. @AuditableList annotation has the property comparatorFields() create a DynamicComparator with those fields.
2. @AuditableList has a comparator() use that comparator.
3. @AuditField has comparatorFields() create a DynamicComparator with those fields
4. @Auditable has a comparator() use that comparator.
5. Create a new DynamicComparator with all the fields marked with @AuditField