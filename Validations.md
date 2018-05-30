# Entity Validations
There are two validations for a entity class that must pass to generate dao class. 

## Validates Entity annotation
To use ```@GenerateDao```, the entity class must have [```@Entity```](https://docs.oracle.com/javaee/6/api/javax/persistence/Entity.html) annotation. If the annotation is not present the compilation will fail with an error.

## Validates Id annotation
The entity class with ```@GenerateDao```  must have [@Id](https://www.dropwizard.io/0.7.1/docs/manual/hibernate.html) annotation on any of its field. If the [@Id](https://www.dropwizard.io/0.7.1/docs/manual/hibernate.html) is not present the compilation will fail with an error.
## Example
Here's an example of a correct entity class with ```@Id``` and ```@Entity``` annotation.
```java
package com.example;
import com.brahma.dao.annotations.GenerateDao;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@GenerateDao
@Entity
public class BrahmaEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;
}
```
# Default annotation
Brahma dao also provides with an annotation ```@Default``` which saves a default value for a field and the default is used while persisting in database when that particular field is null.
## Example 
Here's a entity class with ```@Default``` annotation.
```java
package com.example;
import com.brahma.dao.annotations.GenerateDao;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import com.brahma.dao.annotations.Default;
import com.brahma.testclass.TestEnum;

@GenerateDao
@Entity
public class BrahmaEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private String id;
    @Default("12345")
    private String orderId;
    public String getId() {
    	return this.id;
    }

    public String getOrderId() {
    	return this.orderId;
    }
    public void setOrderId(String orderId) {
        
    }
}
```
### Generated Code
The createOrUpdate method looks like this now.
```java
 public BrahmaEntity createOrUpdate(BrahmaEntity brahmaEntity) {
    if(brahmaEntity.getOrderId() == null) {
      brahmaEntity.setOrderId(String.valueOf("12345"));
    }
    return persist(brahmaEntity);
  }
```
## How to use Default annotation for a generic enum
For a generic enum the user needs to indicate that the annotated field is a enum.Here's an example how to do it.The generic enum looks like this- 
```java 
package com.brahma.testclass;

public enum TestEnum {
    YES;
}
```

Here's the entity class for which a dao needs to generated.The user needs to pass clazz value as [Enum](https://docs.oracle.com/javase/7/docs/api/java/lang/Enum.html) to indicate that the annotated field is a enum.
```java
package com.example;
import com.brahma.dao.annotations.GenerateDao;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import com.brahma.dao.annotations.Default;
import com.brahma.testclass.TestEnum;

@GenerateDao(supportSearchVariations = true)
@Entity
public class BrahmaEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private String id;
    @Default(value = "YES", clazz = Enum.class)
    private TestEnum testEnum;
    public String getTestEnum() {
        return null;
    }
    public void setTestEnum(TestEnum orderId) {
         
    }

}
```
### Generated Code
Now the generated CreateOrMethod looks like this -
```java
 public BrahmaEntity createOrUpdate(BrahmaEntity brahmaEntity) {
    if(brahmaEntity.getTestEnum() == null) {
      brahmaEntity.setTestEnum(TestEnum.YES);
    }
    return persist(brahmaEntity);
  }
```

