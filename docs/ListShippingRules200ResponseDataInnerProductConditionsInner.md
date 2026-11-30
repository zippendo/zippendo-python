# ListShippingRules200ResponseDataInnerProductConditionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Condition type discriminator | 
**match** | **str** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. | 
**skus** | **List[str]** | The SKUs the condition looks for | 
**shipping_price** | **float** | Shipping price when the condition matches | 
**currency** | **str** | ISO 4217 currency code | 
**length_cm** | **float** | Length in cm | 
**width_cm** | **float** | Width in cm | 
**height_cm** | **float** | Height in cm | 

## Example

```python
from zippendo.models.list_shipping_rules200_response_data_inner_product_conditions_inner import ListShippingRules200ResponseDataInnerProductConditionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListShippingRules200ResponseDataInnerProductConditionsInner from a JSON string
list_shipping_rules200_response_data_inner_product_conditions_inner_instance = ListShippingRules200ResponseDataInnerProductConditionsInner.from_json(json)
# print the JSON string representation of the object
print(ListShippingRules200ResponseDataInnerProductConditionsInner.to_json())

# convert the object into a dict
list_shipping_rules200_response_data_inner_product_conditions_inner_dict = list_shipping_rules200_response_data_inner_product_conditions_inner_instance.to_dict()
# create an instance of ListShippingRules200ResponseDataInnerProductConditionsInner from a dict
list_shipping_rules200_response_data_inner_product_conditions_inner_from_dict = ListShippingRules200ResponseDataInnerProductConditionsInner.from_dict(list_shipping_rules200_response_data_inner_product_conditions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


