# ListOrders200ResponseDataInnerShippingRule

The shipping rule selected for the order. Null when it has none, or when the rule belongs to a brand other than the one you are viewing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique shipping rule identifier. | 
**name** | **str** | Display name of the shipping rule. | 
**internal_name** | **str** | The rule&#39;s internal name, shown to your team instead of its checkout name. | [optional] 

## Example

```python
from zippendo.models.list_orders200_response_data_inner_shipping_rule import ListOrders200ResponseDataInnerShippingRule

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrders200ResponseDataInnerShippingRule from a JSON string
list_orders200_response_data_inner_shipping_rule_instance = ListOrders200ResponseDataInnerShippingRule.from_json(json)
# print the JSON string representation of the object
print(ListOrders200ResponseDataInnerShippingRule.to_json())

# convert the object into a dict
list_orders200_response_data_inner_shipping_rule_dict = list_orders200_response_data_inner_shipping_rule_instance.to_dict()
# create an instance of ListOrders200ResponseDataInnerShippingRule from a dict
list_orders200_response_data_inner_shipping_rule_from_dict = ListOrders200ResponseDataInnerShippingRule.from_dict(list_orders200_response_data_inner_shipping_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


