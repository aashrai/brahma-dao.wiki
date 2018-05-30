There are search variations that can be generated using ```@GenerateDao``` annotation. To generate more search methods, we need to pass ```supportSearchVariations = true```.

## Example
Entity class with ```supportSearchVariations``` as ```true``` looks like this-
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
    @Default("12345")
    private String orderId;
     public String getOrderId() {
    	return this.orderId;
    }
    public void setOrderId(String orderId) {
        
    }
}
```
### Generated Code 
```java

package com.example;

import com.brahma.dao.meta.SearchMeta;
import com.brahma.dao.meta.SortType;
import com.brahma.testclass.TestEnum;
import io.dropwizard.hibernate.AbstractDAO;
import java.lang.Integer;
import java.lang.String;
import java.util.ArrayList;
import java.util.List;
import javax.persistence.criteria.CriteriaBuilder;
import javax.persistence.criteria.CriteriaQuery;
import javax.persistence.criteria.Predicate;
import javax.persistence.criteria.Root;
import javax.ws.rs.ProcessingException;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.query.Query;

public class Brahma_BrahmaEntityDao extends AbstractDAO<BrahmaEntity> {

  public Brahma_BrahmaEntityDao(SessionFactory sessionFactory) {
    super(sessionFactory);
  }

  public BrahmaEntity createOrUpdate(BrahmaEntity brahmaEntity) {
    if(brahmaEntity.getOrderId() == null) {
      brahmaEntity.setOrderId(String.valueOf("12345"));
    }
    if(brahmaEntity.getTestEnum() == null) {
      brahmaEntity.setTestEnum(TestEnum.YES);
    }
    return persist(brahmaEntity);
  }

  public BrahmaEntity getById(String id) {
    return get(id);
  }
  .
  .
  .
  public List<BrahmaEntity> search(BrahmaEntity searchQuery) {
      return getSearchQuery(searchQuery).list();
  }

  public BrahmaEntity searchUniqueResult(BrahmaEntity searchQuery) {
    return getSearchQuery(searchQuery).uniqueResult();
  }
  .
  .
  .
  .
  public List<BrahmaEntity> search(BrahmaEntity searchQuery, SearchMeta searchParams) throws
      ProcessingException {
    if (searchParams != null) {
      Integer querySize = searchParams.getMaxResults() != null ? searchParams.getMaxResults() : 1000;
      Integer queryIndex = searchParams.getFirstResult() != null ? searchParams.getFirstResult() : 0;
      return getSearchQueryWithParams(searchQuery,searchParams).setMaxResults(querySize).setFirstResult(queryIndex).list();
    }
    throw new ProcessingException("searchParams object found null ");
  }

  public List<BrahmaEntity> search(BrahmaEntity searchQuery,
      List<Predicate> searchRestrictions, Root<BrahmaEntity> from, CriteriaQuery<BrahmaEntity> query) {
    return getSearchQueryWithPredicateList(searchQuery,searchRestrictions, from, query).list();
  }

  public List<BrahmaEntity> search(BrahmaEntity searchQuery, SearchMeta searchParams,
      List<Predicate> searchRestrictions,Root<BrahmaEntity> from, CriteriaQuery<BrahmaEntity> query) throws ProcessingException {
    if (searchParams != null) {
      Integer querySize = searchParams.getMaxResults() != null ? searchParams.getMaxResults() : 1000;
      Integer queryIndex = searchParams.getFirstResult() != null ? searchParams.getFirstResult() : 0;
      return getSearchQueryWithParamsAndPredicateList(searchQuery,searchParams,searchRestrictions, from, query).setMaxResults(querySize).setFirstResult(queryIndex).list();
    }
    throw new ProcessingException("searchParams object found null ");
  }
}
```
## Generated Methods description
With ```supportSearchVariations``` as ```true```, three more overloaded search methods are generated.

* search(Entity, ```SearchMeta```) - Here search takes place with search parameters using ```SearchMeta```.SearchMeta includes ```sorting```, ```getFirstResult``` and ```getMaxResutlts```. Particular page of the result set can be selected using SearchMeta class.
* search(Entity, List<[```Predicate```](https://docs.oracle.com/javaee/6/api/javax/persistence/criteria/Predicate.html)>, [```Root```](https://docs.oracle.com/javaee/6/api/javax/persistence/criteria/Root.html), [```CriteriaQuery```](https://docs.oracle.com/javaee/6/api/javax/persistence/criteria/CriteriaQuery.html)) - Here search takes place with user defined  Predicate List.
* search(Entity, ```SearchMeta```, List<[```Predicate```](https://docs.oracle.com/javaee/6/api/javax/persistence/criteria/Predicate.html)>, [```Root```](https://docs.oracle.com/javaee/6/api/javax/persistence/criteria/Root.html), [CriteriaQuery](https://docs.oracle.com/javaee/6/api/javax/persistence/criteria/CriteriaQuery.html)) - Here search takes place with both ```SearchMeta``` and user defined ```Predicate``` List.


