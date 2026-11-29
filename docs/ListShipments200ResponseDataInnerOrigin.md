# ListShipments200ResponseDataInnerOrigin

The sender's city and country, or null when the shipment has no sender.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**city** | **str** | City name. | 
**country_code** | **str** | ISO 3166-1 alpha-2 country code. | 

## Example

```python
from zippendo.models.list_shipments200_response_data_inner_origin import ListShipments200ResponseDataInnerOrigin

# TODO update the JSON string below
json = "{}"
# create an instance of ListShipments200ResponseDataInnerOrigin from a JSON string
list_shipments200_response_data_inner_origin_instance = ListShipments200ResponseDataInnerOrigin.from_json(json)
# print the JSON string representation of the object
print(ListShipments200ResponseDataInnerOrigin.to_json())

# convert the object into a dict
list_shipments200_response_data_inner_origin_dict = list_shipments200_response_data_inner_origin_instance.to_dict()
# create an instance of ListShipments200ResponseDataInnerOrigin from a dict
list_shipments200_response_data_inner_origin_from_dict = ListShipments200ResponseDataInnerOrigin.from_dict(list_shipments200_response_data_inner_origin_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


