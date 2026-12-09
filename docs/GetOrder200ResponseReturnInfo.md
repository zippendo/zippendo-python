# GetOrder200ResponseReturnInfo

Return facts, on a return order only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**original_order** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  | 
**approval_status** | **str** | Whether the return waits for the merchant&#39;s approval. | 
**refund_status** | **str** | Where the refund for the return stands. | 
**fee** | [**GetOrder200ResponseReturnInfoFee**](GetOrder200ResponseReturnInfoFee.md) |  | [optional] 
**refund** | [**GetOrder200ResponseReturnInfoRefund**](GetOrder200ResponseReturnInfoRefund.md) |  | [optional] 
**send_yourself** | **bool** | The customer sends it themselves, so no return label is created for it. | 
**customer_tracking_number** | **str** | The tracking number the customer added to a return they send themselves. | 
**decided_at** | **str** | When it was approved or rejected (ISO 8601). | 
**rejection_reason** | **str** | Why it was rejected: used_or_worn, not_original_condition, missing_parts, outside_return_window, not_returnable or other. A return rejected before these existed may hold free text. | 
**rejection_note** | **str** | The note sent to the customer with a rejection. | 
**received_at** | **str** | When it was marked as received (ISO 8601). | 
**lines** | [**List[GetOrder200ResponseReturnInfoLinesInner]**](GetOrder200ResponseReturnInfoLinesInner.md) | Why each line came back, and the condition it arrived in. | 

## Example

```python
from zippendo.models.get_order200_response_return_info import GetOrder200ResponseReturnInfo

# TODO update the JSON string below
json = "{}"
# create an instance of GetOrder200ResponseReturnInfo from a JSON string
get_order200_response_return_info_instance = GetOrder200ResponseReturnInfo.from_json(json)
# print the JSON string representation of the object
print(GetOrder200ResponseReturnInfo.to_json())

# convert the object into a dict
get_order200_response_return_info_dict = get_order200_response_return_info_instance.to_dict()
# create an instance of GetOrder200ResponseReturnInfo from a dict
get_order200_response_return_info_from_dict = GetOrder200ResponseReturnInfo.from_dict(get_order200_response_return_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


