To generate dao classes, we need to use ```@GenerateDao``` annotation with entity classes. ```@GenerateDao```  annotation can only be used with [```@Entity```](https://docs.oracle.com/javaee/6/api/javax/persistence/Entity.html) annotation.

# Example
Here's a entity class for which a dao needs to be generated.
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
   
    private String orderId;
    public Integer getId() {
    	return this.id;
    }

    public String getOrderId() {
    	return this.orderId;
    }
    
}
```

## Generated Code
```java
package com.example.dao;

import com.brahma.testclass.TestEnum;
import io.dropwizard.hibernate.AbstractDAO;
import java.lang.String;
import java.util.ArrayList;
import java.util.List;
import javax.persistence.criteria.CriteriaBuilder;
import javax.persistence.criteria.CriteriaQuery;
import javax.persistence.criteria.Predicate;
import javax.persistence.criteria.Root;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.query.Query;

public class Brahma_BrahmaEntityDao extends AbstractDAO<BrahmaEntity> {

  public Brahma_BrahmaEntityDao(SessionFactory sessionFactory) {
    super(sessionFactory);
  }

  public BrahmaEntity createOrUpdate(BrahmaEntity brahmaEntity) {

    return persist(brahmaEntity);
  }

  public BrahmaEntity getById(Integer id) {
    return get(id);
  }

  protected List<Predicate> getPredicateList(BrahmaEntity searchQuery,
      CriteriaBuilder criteriaBuilder, Root<BrahmaEntity> from) {
    List<Predicate> searchRestrictions = new ArrayList<>();
    if (searchQuery.getId() != null) {
      searchRestrictions.add(criteriaBuilder.equal(from.get("id"), searchQuery.getId()));
    }
    if (searchQuery.getOrderId() != null) {
      searchRestrictions.add(criteriaBuilder.equal(from.get("orderId"), searchQuery.getOrderId()));
    }
    return searchRestrictions;
  }
  protected Query<BrahmaEntity> getSearchQuery(BrahmaEntity searchQuery) {
    Session session = this.currentSession();
    CriteriaBuilder criteriaBuilder = session.getCriteriaBuilder();
    CriteriaQuery<BrahmaEntity> query = criteriaBuilder.createQuery(BrahmaEntity.class);
    Root<BrahmaEntity> from = query.from(BrahmaEntity.class);
    CriteriaQuery<BrahmaEntity> select = query.select(from);
    List<Predicate> searchRestrictions = getPredicateList(searchQuery,criteriaBuilder,from);
    select = select.where(searchRestrictions.toArray(new Predicate[searchRestrictions.size()]));
    return session.createQuery(select);
  }

  public List<BrahmaEntity> search(BrahmaEntity searchQuery) {
      return getSearchQuery(searchQuery).list();
  }

  public BrahmaEntity searchUniqueResult(BrahmaEntity searchQuery) {
      return getSearchQuery(searchQuery).uniqueResult();
    }
}
```
## Generated Methods Description
* createOrUpdate() - It persists a object in the database. It creates/updates a row in the database.
* getById() - Retrieves a row from the table of the particular entity with value of field with [@Id](https://docs.oracle.com/javaee/6/api/javax/persistence/Id.html) annotation.
* getSearchQuery() - Retrieves a search Query for that particular entity class. This method can only be used by a subclass.
*  search() - Retrieves a list of entity objects for the search query returned from getSearchQuery * method.
* searchUniqueResult() - Returns single instance that matches the query, or null if the query returns no results.