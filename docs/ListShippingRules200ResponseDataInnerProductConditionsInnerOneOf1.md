# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Condition type discriminator | 
**match** | **str** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. | 
**length_cm** | **float** | Length in cm | 
**width_cm** | **float** | Width in cm | 
**height_cm** | **float** | Height in cm | 
**shipping_price** | **float** | Shipping price when the condition matches | 
**currency** | **str** | ISO 4217 currency code | 

## Example

```python
from zippendo.models.list_shipping_rules200_response_data_inner_product_conditions_inner_one_of1 import ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1

# TODO update the JSON string below
json = "{}"
# create an instance of ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1 from a JSON string
list_shipping_rules200_response_data_inner_product_conditions_inner_one_of1_instance = ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1.from_json(json)
# print the JSON string representation of the object
print(ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1.to_json())

# convert the object into a dict
list_shipping_rules200_response_data_inner_product_conditions_inner_one_of1_dict = list_shipping_rules200_response_data_inner_product_conditions_inner_one_of1_instance.to_dict()
# create an instance of ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1 from a dict
list_shipping_rules200_response_data_inner_product_conditions_inner_one_of1_from_dict = ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1.from_dict(list_shipping_rules200_response_data_inner_product_conditions_inner_one_of1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


