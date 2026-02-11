# Fraud ring identification with Python and a simple, detailed view with PBI.
Educational project using python in order to identify potential fraud rings which are connected through shared customer atributes.

## Final result:
Within the data, numerous fraud rings were identified through shared atributes within customers. 
These include shared IP addresses, device IDs, etc.
Results can be investigated further, after identifying the rings, atributes ( like clustered IPs or shared devices ) may be flagged or blocked to prevent fraudulent applications.

Simple detail view of the PBI ( Biggest ring selected ), can be improved depending on the business question that needs answers ( most frequent device, IP, etc.), and should be adjusted to make it more visually appealing for the viewer.
![Fraud_rings](Fraud_rings.png)

## Libraries used:
- pandas
- numpy
