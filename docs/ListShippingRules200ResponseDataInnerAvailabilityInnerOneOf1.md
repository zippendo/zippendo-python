# ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Availability condition type | 
**match** | **str** | &#x60;allItemsFit&#x60;: every cart item fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item does not. Items without dimensions count as fitting. | 
**length_cm** | **float** | Length in cm | 
**width_cm** | **float** | Width in cm | 
**height_cm** | **float** | Height in cm | 

## Example

```python
from zippendo.models.list_shipping_rules200_response_data_inner_availability_inner_one_of1 import ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1

# TODO update the JSON string below
json = "{}"
# create an instance of ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1 from a JSON string
list_shipping_rules200_response_data_inner_availability_inner_one_of1_instance = ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1.from_json(json)
# print the JSON string representation of the object
print(ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1.to_json())

# convert the object into a dict
list_shipping_rules200_response_data_inner_availability_inner_one_of1_dict = list_shipping_rules200_response_data_inner_availability_inner_one_of1_instance.to_dict()
# create an instance of ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1 from a dict
list_shipping_rules200_response_data_inner_availability_inner_one_of1_from_dict = ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1.from_dict(list_shipping_rules200_response_data_inner_availability_inner_one_of1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


