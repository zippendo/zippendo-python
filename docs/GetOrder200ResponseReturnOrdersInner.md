# GetOrder200ResponseReturnOrdersInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **str** | The return order&#39;s ID. | 
**order_number** | **str** | The return order&#39;s number. | 
**stage** | **str** | needs_approval: waits for the merchant&#39;s decision; open: approved or needing no approval, not yet received; received: marked received; rejected: rejected. | 
**send_yourself** | **bool** | The customer sends it themselves. | 
**original_order** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  | 
**customer_name** | **str** | Customer name. | 
**customer_email** | **str** | Customer email. | 
**item_count** | **int** | Units coming back. | 
**reasons** | **List[str]** | The reasons given, in the portal&#39;s default language, each once. | 
**total_amount** | **float** | What the returned items cost. | 
**currency** | **str** | Currency of the amount. | 
**shipment_status** | **str** | Status of its first return shipment, or null without one. | 
**created_at** | **str** | When the return was made (ISO 8601). | 
**received_at** | **str** | When it was marked received (ISO 8601). | 
**status** | **str** | The return order&#39;s status. | 

## Example

```python
from zippendo.models.get_order200_response_return_orders_inner import GetOrder200ResponseReturnOrdersInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetOrder200ResponseReturnOrdersInner from a JSON string
get_order200_response_return_orders_inner_instance = GetOrder200ResponseReturnOrdersInner.from_json(json)
# print the JSON string representation of the object
print(GetOrder200ResponseReturnOrdersInner.to_json())

# convert the object into a dict
get_order200_response_return_orders_inner_dict = get_order200_response_return_orders_inner_instance.to_dict()
# create an instance of GetOrder200ResponseReturnOrdersInner from a dict
get_order200_response_return_orders_inner_from_dict = GetOrder200ResponseReturnOrdersInner.from_dict(get_order200_response_return_orders_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


