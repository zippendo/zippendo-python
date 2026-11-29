# ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Availability condition type | 
**match** | **str** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. | 
**skus** | **List[str]** | The SKUs the condition looks for | 

## Example

```python
from zippendo.models.list_shipping_rules200_response_data_inner_availability_inner_one_of import ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf

# TODO update the JSON string below
json = "{}"
# create an instance of ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf from a JSON string
list_shipping_rules200_response_data_inner_availability_inner_one_of_instance = ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf.from_json(json)
# print the JSON string representation of the object
print(ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf.to_json())

# convert the object into a dict
list_shipping_rules200_response_data_inner_availability_inner_one_of_dict = list_shipping_rules200_response_data_inner_availability_inner_one_of_instance.to_dict()
# create an instance of ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf from a dict
list_shipping_rules200_response_data_inner_availability_inner_one_of_from_dict = ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf.from_dict(list_shipping_rules200_response_data_inner_availability_inner_one_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


