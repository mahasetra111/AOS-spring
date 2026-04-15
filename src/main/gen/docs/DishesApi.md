# DishesApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getAllDishes**](DishesApi.md#getAllDishes) | **GET** /dishes | Récupérer la liste de tous les plats |
| [**updateDishIngredients**](DishesApi.md#updateDishIngredients) | **PUT** /dishes/{id}/ingredients | Modifier la liste des ingrédients associés à un plat |


<a id="getAllDishes"></a>
# **getAllDishes**
> List&lt;Dish&gt; getAllDishes()

Récupérer la liste de tous les plats

### Example
```java
// Import classes:
import org.openapitools.client.ApiClient;
import org.openapitools.client.ApiException;
import org.openapitools.client.Configuration;
import org.openapitools.client.models.*;
import org.openapitools.client.api.DishesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    DishesApi apiInstance = new DishesApi(defaultClient);
    try {
      List<Dish> result = apiInstance.getAllDishes();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DishesApi#getAllDishes");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**List&lt;Dish&gt;**](Dish.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Liste des plats enregistrés en base de données, avec leurs ingrédients |  -  |

<a id="updateDishIngredients"></a>
# **updateDishIngredients**
> Dish updateDishIngredients(id, ingredient)

Modifier la liste des ingrédients associés à un plat

Associe ou dissocie des ingrédients au plat identifié par {id}. Le corps de la requête doit contenir la liste complète des ingrédients à associer au plat après l&#39;opération. Les ingrédients fournis dont les informations diffèrent de ceux enregistrés en base de données sont ignorés (cet endpoint ne permet pas de modifier les données des ingrédients). 

### Example
```java
// Import classes:
import org.openapitools.client.ApiClient;
import org.openapitools.client.ApiException;
import org.openapitools.client.Configuration;
import org.openapitools.client.models.*;
import org.openapitools.client.api.DishesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    DishesApi apiInstance = new DishesApi(defaultClient);
    Long id = 56L; // Long | Identifiant du plat
    List<Ingredient> ingredient = Arrays.asList(); // List<Ingredient> | Liste des ingrédients à associer au plat. Ce corps de requête est obligatoire. 
    try {
      Dish result = apiInstance.updateDishIngredients(id, ingredient);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DishesApi#updateDishIngredients");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **Long**| Identifiant du plat | |
| **ingredient** | [**List&lt;Ingredient&gt;**](Ingredient.md)| Liste des ingrédients à associer au plat. Ce corps de requête est obligatoire.  | |

### Return type

[**Dish**](Dish.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, text/plain

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plat mis à jour avec la nouvelle liste d&#39;ingrédients |  -  |
| **400** | Corps de la requête manquant ou invalide |  -  |
| **404** | Plat non trouvé |  -  |

