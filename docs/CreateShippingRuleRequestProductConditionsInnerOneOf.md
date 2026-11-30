# CreateShippingRuleRequestProductConditionsInnerOneOf


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Condition type discriminator | 
**match** | **str** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. | 
**skus** | **List[str]** | The SKUs the condition looks for | 
**shipping_price** | **float** | Shipping price when the condition matches | 
**currency** | **str** | ISO 4217 currency code | 

## Example

```python
from zippendo.models.create_shipping_rule_request_product_conditions_inner_one_of import CreateShippingRuleRequestProductConditionsInnerOneOf

# TODO update the JSON string below
json = "{}"
# create an instance of CreateShippingRuleRequestProductConditionsInnerOneOf from a JSON string
create_shipping_rule_request_product_conditions_inner_one_of_instance = CreateShippingRuleRequestProductConditionsInnerOneOf.from_json(json)
# print the JSON string representation of the object
print(CreateShippingRuleRequestProductConditionsInnerOneOf.to_json())

# convert the object into a dict
create_shipping_rule_request_product_conditions_inner_one_of_dict = create_shipping_rule_request_product_conditions_inner_one_of_instance.to_dict()
# create an instance of CreateShippingRuleRequestProductConditionsInnerOneOf from a dict
create_shipping_rule_request_product_conditions_inner_one_of_from_dict = CreateShippingRuleRequestProductConditionsInnerOneOf.from_dict(create_shipping_rule_request_product_conditions_inner_one_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


