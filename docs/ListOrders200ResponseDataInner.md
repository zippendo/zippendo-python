# ListOrders200ResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique order ID. | 
**order_number** | **str** | Human-readable order number. | 
**customer_name** | **str** | Customer full name. | [optional] 
**customer_email** | **str** | Customer email address. | [optional] 
**status** | **str** | Order fulfillment status derived from its shipments. | 
**type** | **str** | Whether the order is a sale or a return of one. | [optional] 
**brand_id** | **str** | Brand this record belongs to, or null when it is organization-wide | 
**subtotal_amount** | **float** | Order subtotal before shipping and tax. | [optional] 
**total_amount** | **float** | Order grand total. | [optional] 
**currency** | **str** | ISO 4217 currency code. | [optional] 
**destination** | [**ListOrders200ResponseDataInnerDestination**](ListOrders200ResponseDataInnerDestination.md) |  | 
**shipping_rule** | [**ListOrders200ResponseDataInnerShippingRule**](ListOrders200ResponseDataInnerShippingRule.md) |  | 
**shipment_count** | **int** | Number of shipments created for the order. | 
**tracking_status** | **str** | Where the order&#39;s parcels are, from the tracking of its outbound shipments. With several shipments, an exception or a return shows first, then the shipment furthest behind. Left out while part of the order is not sent yet or has no tracking status. | [optional] 
**order_channel** | [**ListOrders200ResponseDataInnerOrderChannel**](ListOrders200ResponseDataInnerOrderChannel.md) |  | 
**created_at** | **str** | Creation timestamp (ISO 8601). | 
**updated_at** | **str** | Last update timestamp (ISO 8601). | 

## Example

```python
from zippendo.models.list_orders200_response_data_inner import ListOrders200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrders200ResponseDataInner from a JSON string
list_orders200_response_data_inner_instance = ListOrders200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(ListOrders200ResponseDataInner.to_json())

# convert the object into a dict
list_orders200_response_data_inner_dict = list_orders200_response_data_inner_instance.to_dict()
# create an instance of ListOrders200ResponseDataInner from a dict
list_orders200_response_data_inner_from_dict = ListOrders200ResponseDataInner.from_dict(list_orders200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


