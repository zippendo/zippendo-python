# ListShipments200ResponseDataInnerShippingRule

The shipping rule the shipment is sent with: its own, else its order's. Null when it has none, or when the rule belongs to a brand other than the one you are viewing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique shipping rule identifier. | 
**name** | **str** | Display name of the shipping rule. | 
**internal_name** | **str** | The rule&#39;s internal name, shown to your team instead of its checkout name. | [optional] 

## Example

```python
from zippendo.models.list_shipments200_response_data_inner_shipping_rule import ListShipments200ResponseDataInnerShippingRule

# TODO update the JSON string below
json = "{}"
# create an instance of ListShipments200ResponseDataInnerShippingRule from a JSON string
list_shipments200_response_data_inner_shipping_rule_instance = ListShipments200ResponseDataInnerShippingRule.from_json(json)
# print the JSON string representation of the object
print(ListShipments200ResponseDataInnerShippingRule.to_json())

# convert the object into a dict
list_shipments200_response_data_inner_shipping_rule_dict = list_shipments200_response_data_inner_shipping_rule_instance.to_dict()
# create an instance of ListShipments200ResponseDataInnerShippingRule from a dict
list_shipments200_response_data_inner_shipping_rule_from_dict = ListShipments200ResponseDataInnerShippingRule.from_dict(list_shipments200_response_data_inner_shipping_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


