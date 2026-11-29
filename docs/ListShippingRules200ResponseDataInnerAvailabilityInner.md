# ListShippingRules200ResponseDataInnerAvailabilityInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Availability condition type | 
**match** | **str** | &#x60;allItemsFit&#x60;: every cart item fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item does not. Items without dimensions count as fitting. | 
**skus** | **List[str]** | The SKUs the condition looks for | 
**length_cm** | **float** | Length in cm | 
**width_cm** | **float** | Width in cm | 
**height_cm** | **float** | Height in cm | 

## Example

```python
from zippendo.models.list_shipping_rules200_response_data_inner_availability_inner import ListShippingRules200ResponseDataInnerAvailabilityInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListShippingRules200ResponseDataInnerAvailabilityInner from a JSON string
list_shipping_rules200_response_data_inner_availability_inner_instance = ListShippingRules200ResponseDataInnerAvailabilityInner.from_json(json)
# print the JSON string representation of the object
print(ListShippingRules200ResponseDataInnerAvailabilityInner.to_json())

# convert the object into a dict
list_shipping_rules200_response_data_inner_availability_inner_dict = list_shipping_rules200_response_data_inner_availability_inner_instance.to_dict()
# create an instance of ListShippingRules200ResponseDataInnerAvailabilityInner from a dict
list_shipping_rules200_response_data_inner_availability_inner_from_dict = ListShippingRules200ResponseDataInnerAvailabilityInner.from_dict(list_shipping_rules200_response_data_inner_availability_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


