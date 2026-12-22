# CreateOrderChannelRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Display name for the channel. | 
**type** | **str** | Type of the order channel. Platform channels (Shopify, WooCommerce, Magento) are created via their connect flows. | 
**brand_id** | **str** | Brand this channel belongs to; null for organization-wide | [optional] 
**enabled** | **bool** | Whether the channel is active. | [optional] [default to True]
**role** | **str** | What Zippendo is used for on this channel. &#x60;orders_and_rates&#x60; (default) imports orders and serves checkout rates. &#x60;rates_only&#x60; serves checkout rates and service-point selection ONLY — orders are owned by an external system such as a WMS, nothing is imported, and no fulfillment or tracking is pushed back to the platform. | [optional] [default to 'orders_and_rates']
**settings** | [**CreateOrderChannelRequestSettings**](CreateOrderChannelRequestSettings.md) |  | [optional] 

## Example

```python
from zippendo.models.create_order_channel_request import CreateOrderChannelRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOrderChannelRequest from a JSON string
create_order_channel_request_instance = CreateOrderChannelRequest.from_json(json)
# print the JSON string representation of the object
print(CreateOrderChannelRequest.to_json())

# convert the object into a dict
create_order_channel_request_dict = create_order_channel_request_instance.to_dict()
# create an instance of CreateOrderChannelRequest from a dict
create_order_channel_request_from_dict = CreateOrderChannelRequest.from_dict(create_order_channel_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


