# GetOrder200ResponseReturnInfoFee

The return fee; null when there is none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **float** | Return fee taken off the refund. | 
**currency** | **str** | Currency of the fee. | 

## Example

```python
from zippendo.models.get_order200_response_return_info_fee import GetOrder200ResponseReturnInfoFee

# TODO update the JSON string below
json = "{}"
# create an instance of GetOrder200ResponseReturnInfoFee from a JSON string
get_order200_response_return_info_fee_instance = GetOrder200ResponseReturnInfoFee.from_json(json)
# print the JSON string representation of the object
print(GetOrder200ResponseReturnInfoFee.to_json())

# convert the object into a dict
get_order200_response_return_info_fee_dict = get_order200_response_return_info_fee_instance.to_dict()
# create an instance of GetOrder200ResponseReturnInfoFee from a dict
get_order200_response_return_info_fee_from_dict = GetOrder200ResponseReturnInfoFee.from_dict(get_order200_response_return_info_fee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


