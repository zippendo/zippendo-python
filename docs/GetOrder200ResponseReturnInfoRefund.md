# GetOrder200ResponseReturnInfoRefund

The refund's details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **float** | Amount refunded. | 
**currency** | **str** | Currency of the refund. | 
**external_id** | **str** | The shop&#39;s refund id; null when recorded only. | 
**refunded_at** | **str** | When it was refunded (ISO 8601). | 
**error** | **str** | Why the last refund attempt failed, as a code. | 

## Example

```python
from zippendo.models.get_order200_response_return_info_refund import GetOrder200ResponseReturnInfoRefund

# TODO update the JSON string below
json = "{}"
# create an instance of GetOrder200ResponseReturnInfoRefund from a JSON string
get_order200_response_return_info_refund_instance = GetOrder200ResponseReturnInfoRefund.from_json(json)
# print the JSON string representation of the object
print(GetOrder200ResponseReturnInfoRefund.to_json())

# convert the object into a dict
get_order200_response_return_info_refund_dict = get_order200_response_return_info_refund_instance.to_dict()
# create an instance of GetOrder200ResponseReturnInfoRefund from a dict
get_order200_response_return_info_refund_from_dict = GetOrder200ResponseReturnInfoRefund.from_dict(get_order200_response_return_info_refund_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


