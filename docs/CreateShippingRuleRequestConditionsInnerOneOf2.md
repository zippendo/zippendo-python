# CreateShippingRuleRequestConditionsInnerOneOf2


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Condition type discriminator | 
**price_type** | **str** | Which cart value the condition compares. &#x60;subtotal&#x60; is the sum of item price × quantity; &#x60;total&#x60; is the &#x60;totalPriceCents&#x60; sent to the shipping quote endpoint, or the subtotal when it is not sent. Checkout rates compare both against the order value the webshop sends. | [optional] [default to 'total']
**min** | **float** | Minimum cart value (inclusive) | 
**max** | **float** | Maximum cart value (inclusive) | 
**shipping_price** | **float** | Shipping price when condition matches | 
**currency** | **str** | ISO 4217 currency code | 

## Example

```python
from zippendo.models.create_shipping_rule_request_conditions_inner_one_of2 import CreateShippingRuleRequestConditionsInnerOneOf2

# TODO update the JSON string below
json = "{}"
# create an instance of CreateShippingRuleRequestConditionsInnerOneOf2 from a JSON string
create_shipping_rule_request_conditions_inner_one_of2_instance = CreateShippingRuleRequestConditionsInnerOneOf2.from_json(json)
# print the JSON string representation of the object
print(CreateShippingRuleRequestConditionsInnerOneOf2.to_json())

# convert the object into a dict
create_shipping_rule_request_conditions_inner_one_of2_dict = create_shipping_rule_request_conditions_inner_one_of2_instance.to_dict()
# create an instance of CreateShippingRuleRequestConditionsInnerOneOf2 from a dict
create_shipping_rule_request_conditions_inner_one_of2_from_dict = CreateShippingRuleRequestConditionsInnerOneOf2.from_dict(create_shipping_rule_request_conditions_inner_one_of2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


