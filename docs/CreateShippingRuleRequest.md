# CreateShippingRuleRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Shipping rule name | 
**internal_name** | **str** | Your own label for the rule in lists and pickers; blank clears it. Checkout shows &#x60;name&#x60;, never this. | [optional] 
**description** | **str** | Optional description | [optional] 
**translations** | [**Dict[str, CreateShippingRuleRequestTranslationsValue]**](CreateShippingRuleRequestTranslationsValue.md) | Checkout name and description per language; a blank field falls back to the rule&#39;s own text | [optional] 
**direction** | **str** | Whether this rule is for outbound or inbound (return) shipments | [optional] [default to 'outbound']
**carrier_id** | **str** | Carrier ID | 
**product_id** | **str** | Product ID from carrier | 
**services** | **List[str]** | List of selected services | 
**additional_parameters** | [**Dict[str, CreateShippingRuleRequestAdditionalParametersValue]**](CreateShippingRuleRequestAdditionalParametersValue.md) | Carrier-specific extra parameters, keyed by the carrier parameter &#x60;key&#x60; from the product&#39;s &#x60;additionalParameters[].key&#x60; (e.g. &#x60;returnFunctionality&#x60;). | [optional] 
**address_id** | **str** | Sender address ID | 
**receiving_countries** | **List[str]** | List of supported country codes | 
**email_notification** | **bool** | Send an email notification to the receiver | [optional] [default to False]
**phone_notification** | **bool** | Send an SMS notification to the receiver | [optional] [default to False]
**min_weight** | **float** | Minimum required weight in kg | [optional] 
**max_weight** | **float** | Maximum allowed weight in kg | [optional] 
**min_order_value** | **float** | Minimum required order value in currency units | [optional] 
**max_order_value** | **float** | Maximum allowed order value in currency units | [optional] 
**conditions** | [**List[CreateShippingRuleRequestConditionsInner]**](CreateShippingRuleRequestConditionsInner.md) | Price tiers; when no &#x60;productConditions&#x60; entry matches, the cheapest tier the cart meets prices the rate | 
**availability** | [**List[CreateShippingRuleRequestAvailabilityInner]**](CreateShippingRuleRequestAvailabilityInner.md) | Conditions the cart must all meet for the rate to be offered, in addition to the weight and order value limits. | [optional] 
**product_conditions** | [**List[CreateShippingRuleRequestProductConditionsInner]**](CreateShippingRuleRequestProductConditionsInner.md) | Price tiers on the products in the cart: SKUs and item sizes. The first one the cart matches prices the rate, ahead of the &#x60;conditions&#x60; tiers; the rate is offered when a tier in either list matches. | [optional] 
**generate_proforma_invoice** | **bool** | Generate proforma invoice for shipments | [optional] [default to False]
**generate_commercial_invoice** | **bool** | Generate commercial invoice for international shipments | [optional] [default to False]
**generate_packing_list** | **bool** | Generate a packing slip with parcel and item details | [optional] [default to False]
**auto_print_labels** | **bool** | Automatically print labels when shipment is sent | [optional] [default to False]
**auto_print_documents** | **bool** | Automatically print documents when shipment is sent | [optional] [default to False]
**auto_print_trigger** | **str** | When automatic printing starts: &#x60;ON_BOOKING&#x60; prints as soon as the shipment is sent, &#x60;ON_SCAN&#x60; waits until the packing slip is scanned. | [optional] [default to 'ON_BOOKING']
**label_printer_id** | **str** | ID of the label printer | [optional] 
**document_printer_id** | **str** | ID of the document printer | [optional] 
**return_shipping_rule_id** | **str** | ID of the return shipping rule | [optional] 
**auto_create_return_shipment** | **bool** | Automatically create and send a return shipment on dispatch | [optional] [default to False]
**brand_id** | **str** | Brand this record is assigned to; null (or omitted outside a brand session) keeps it organization-wide | [optional] 

## Example

```python
from zippendo.models.create_shipping_rule_request import CreateShippingRuleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateShippingRuleRequest from a JSON string
create_shipping_rule_request_instance = CreateShippingRuleRequest.from_json(json)
# print the JSON string representation of the object
print(CreateShippingRuleRequest.to_json())

# convert the object into a dict
create_shipping_rule_request_dict = create_shipping_rule_request_instance.to_dict()
# create an instance of CreateShippingRuleRequest from a dict
create_shipping_rule_request_from_dict = CreateShippingRuleRequest.from_dict(create_shipping_rule_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


