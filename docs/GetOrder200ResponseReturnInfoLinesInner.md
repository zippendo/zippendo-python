# GetOrder200ResponseReturnInfoLinesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_line_id** | **str** | Line on the return order. | 
**return_of_order_line_id** | **str** | The sale&#39;s line it returns. | 
**reason_id** | **str** | Return reason. | 
**comment** | **str** | What the customer wrote. | 
**condition** | **str** | Condition the returned item arrived in. | 
**photo_ids** | **List[str]** | IDs of the photos the customer attached to this line, oldest first. | [optional] 

## Example

```python
from zippendo.models.get_order200_response_return_info_lines_inner import GetOrder200ResponseReturnInfoLinesInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetOrder200ResponseReturnInfoLinesInner from a JSON string
get_order200_response_return_info_lines_inner_instance = GetOrder200ResponseReturnInfoLinesInner.from_json(json)
# print the JSON string representation of the object
print(GetOrder200ResponseReturnInfoLinesInner.to_json())

# convert the object into a dict
get_order200_response_return_info_lines_inner_dict = get_order200_response_return_info_lines_inner_instance.to_dict()
# create an instance of GetOrder200ResponseReturnInfoLinesInner from a dict
get_order200_response_return_info_lines_inner_from_dict = GetOrder200ResponseReturnInfoLinesInner.from_dict(get_order200_response_return_info_lines_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


