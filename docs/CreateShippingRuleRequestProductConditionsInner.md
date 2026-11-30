# CreateShippingRuleRequestProductConditionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Condition type discriminator | 
**match** | **str** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. | 
**skus** | **List[str]** | The SKUs the condition looks for | 
**shipping_price** | **float** | Shipping price when the condition matches | 
**currency** | **str** | ISO 4217 currency code | 
**length_cm** | **float** | Length in cm | 
**width_cm** | **float** | Width in cm | 
**height_cm** | **float** | Height in cm | 

## Example

```python
from zippendo.models.create_shipping_rule_request_product_conditions_inner import CreateShippingRuleRequestProductConditionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of CreateShippingRuleRequestProductConditionsInner from a JSON string
create_shipping_rule_request_product_conditions_inner_instance = CreateShippingRuleRequestProductConditionsInner.from_json(json)
# print the JSON string representation of the object
print(CreateShippingRuleRequestProductConditionsInner.to_json())

# convert the object into a dict
create_shipping_rule_request_product_conditions_inner_dict = create_shipping_rule_request_product_conditions_inner_instance.to_dict()
# create an instance of CreateShippingRuleRequestProductConditionsInner from a dict
create_shipping_rule_request_product_conditions_inner_from_dict = CreateShippingRuleRequestProductConditionsInner.from_dict(create_shipping_rule_request_product_conditions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


