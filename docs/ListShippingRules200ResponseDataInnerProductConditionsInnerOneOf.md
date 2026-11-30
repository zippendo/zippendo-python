# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Condition type discriminator | 
**match** | **str** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. | 
**skus** | **List[str]** | The SKUs the condition looks for | 
**shipping_price** | **float** | Shipping price when the condition matches | 
**currency** | **str** | ISO 4217 currency code | 

## Example

```python
from zippendo.models.list_shipping_rules200_response_data_inner_product_conditions_inner_one_of import ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf

# TODO update the JSON string below
json = "{}"
# create an instance of ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf from a JSON string
list_shipping_rules200_response_data_inner_product_conditions_inner_one_of_instance = ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf.from_json(json)
# print the JSON string representation of the object
print(ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf.to_json())

# convert the object into a dict
list_shipping_rules200_response_data_inner_product_conditions_inner_one_of_dict = list_shipping_rules200_response_data_inner_product_conditions_inner_one_of_instance.to_dict()
# create an instance of ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf from a dict
list_shipping_rules200_response_data_inner_product_conditions_inner_one_of_from_dict = ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf.from_dict(list_shipping_rules200_response_data_inner_product_conditions_inner_one_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


