# IngredientsApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getAllIngredients**](IngredientsApi.md#getAllIngredients) | **GET** /ingredients | Récupérer la liste de tous les ingrédients |
| [**getIngredientById**](IngredientsApi.md#getIngredientById) | **GET** /ingredients/{id} | Récupérer un ingrédient par son identifiant |
| [**getIngredientStock**](IngredientsApi.md#getIngredientStock) | **GET** /ingredients/{id}/stock | Récupérer la valeur du stock d&#39;un ingrédient à une date donnée |


<a id="getAllIngredients"></a>
# **getAllIngredients**
> List&lt;Ingredient&gt; getAllIngredients()

Récupérer la liste de tous les ingrédients

### Example
```java
// Import classes:
import org.openapitools.client.ApiClient;
import org.openapitools.client.ApiException;
import org.openapitools.client.Configuration;
import org.openapitools.client.models.*;
import org.openapitools.client.api.IngredientsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    IngredientsApi apiInstance = new IngredientsApi(defaultClient);
    try {
      List<Ingredient> result = apiInstance.getAllIngredients();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling IngredientsApi#getAllIngredients");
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

[**List&lt;Ingredient&gt;**](Ingredient.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Liste des ingrédients enregistrés en base de données |  -  |

<a id="getIngredientById"></a>
# **getIngredientById**
> Ingredient getIngredientById(id)

Récupérer un ingrédient par son identifiant

### Example
```java
// Import classes:
import org.openapitools.client.ApiClient;
import org.openapitools.client.ApiException;
import org.openapitools.client.Configuration;
import org.openapitools.client.models.*;
import org.openapitools.client.api.IngredientsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    IngredientsApi apiInstance = new IngredientsApi(defaultClient);
    Long id = 56L; // Long | Identifiant de l'ingrédient
    try {
      Ingredient result = apiInstance.getIngredientById(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling IngredientsApi#getIngredientById");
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
| **id** | **Long**| Identifiant de l&#39;ingrédient | |

### Return type

[**Ingredient**](Ingredient.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/plain

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | L&#39;ingrédient correspondant à l&#39;identifiant fourni |  -  |
| **404** | Ingrédient non trouvé |  -  |

<a id="getIngredientStock"></a>
# **getIngredientStock**
> StockValue getIngredientStock(id, at, unit)

Récupérer la valeur du stock d&#39;un ingrédient à une date donnée

### Example
```java
// Import classes:
import org.openapitools.client.ApiClient;
import org.openapitools.client.ApiException;
import org.openapitools.client.Configuration;
import org.openapitools.client.models.*;
import org.openapitools.client.api.IngredientsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    IngredientsApi apiInstance = new IngredientsApi(defaultClient);
    Long id = 56L; // Long | Identifiant de l'ingrédient
    OffsetDateTime at = OffsetDateTime.parse("2024-01-15T10:00:00"); // OffsetDateTime | Date/heure à laquelle on souhaite connaître le stock (format ISO 8601)
    String unit = "PCS"; // String | Unité de mesure du stock
    try {
      StockValue result = apiInstance.getIngredientStock(id, at, unit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling IngredientsApi#getIngredientStock");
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
| **id** | **Long**| Identifiant de l&#39;ingrédient | |
| **at** | **OffsetDateTime**| Date/heure à laquelle on souhaite connaître le stock (format ISO 8601) | |
| **unit** | **String**| Unité de mesure du stock | [enum: PCS, KG, L] |

### Return type

[**StockValue**](StockValue.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/plain

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Valeur du stock de l&#39;ingrédient pour l&#39;unité et la date spécifiées |  -  |
| **400** | Paramètre(s) obligatoire(s) manquant(s) |  -  |
| **404** | Ingrédient non trouvé |  -  |

