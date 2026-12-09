# GetOrder200ResponseReturnInfoOriginalOrder

The sale this order returns; null once that sale is deleted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **str** | The sale&#39;s order ID. | 
**order_number** | **str** | The sale&#39;s order number. | 

## Example

```python
from zippendo.models.get_order200_response_return_info_original_order import GetOrder200ResponseReturnInfoOriginalOrder

# TODO update the JSON string below
json = "{}"
# create an instance of GetOrder200ResponseReturnInfoOriginalOrder from a JSON string
get_order200_response_return_info_original_order_instance = GetOrder200ResponseReturnInfoOriginalOrder.from_json(json)
# print the JSON string representation of the object
print(GetOrder200ResponseReturnInfoOriginalOrder.to_json())

# convert the object into a dict
get_order200_response_return_info_original_order_dict = get_order200_response_return_info_original_order_instance.to_dict()
# create an instance of GetOrder200ResponseReturnInfoOriginalOrder from a dict
get_order200_response_return_info_original_order_from_dict = GetOrder200ResponseReturnInfoOriginalOrder.from_dict(get_order200_response_return_info_original_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


