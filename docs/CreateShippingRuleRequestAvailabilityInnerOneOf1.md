# CreateShippingRuleRequestAvailabilityInnerOneOf1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Availability condition type | 
**match** | **str** | &#x60;allItemsFit&#x60;: every cart item fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item does not. Items without dimensions count as fitting. | 
**length_cm** | **float** | Length in cm | 
**width_cm** | **float** | Width in cm | 
**height_cm** | **float** | Height in cm | 

## Example

```python
from zippendo.models.create_shipping_rule_request_availability_inner_one_of1 import CreateShippingRuleRequestAvailabilityInnerOneOf1

# TODO update the JSON string below
json = "{}"
# create an instance of CreateShippingRuleRequestAvailabilityInnerOneOf1 from a JSON string
create_shipping_rule_request_availability_inner_one_of1_instance = CreateShippingRuleRequestAvailabilityInnerOneOf1.from_json(json)
# print the JSON string representation of the object
print(CreateShippingRuleRequestAvailabilityInnerOneOf1.to_json())

# convert the object into a dict
create_shipping_rule_request_availability_inner_one_of1_dict = create_shipping_rule_request_availability_inner_one_of1_instance.to_dict()
# create an instance of CreateShippingRuleRequestAvailabilityInnerOneOf1 from a dict
create_shipping_rule_request_availability_inner_one_of1_from_dict = CreateShippingRuleRequestAvailabilityInnerOneOf1.from_dict(create_shipping_rule_request_availability_inner_one_of1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


