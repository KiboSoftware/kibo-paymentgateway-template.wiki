The following table describes the success/failure codes:

| Code     | Meaning                                                                                                                                                                                             |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Success  | Returned when a valid request is successfully processed. Note:  Your payment gateway may have multiple success codes that will need to be mapped                                                    |
| Timeout  | Returned when a   request  times out before it is finished processing.                                                                                                                              |
| Reject   | Sent   when  a valid transaction is processed but gets rejected. For example, when a credit card payment is successfully processed but the credit card has insufficient funds to cover the payment. |
| Unauth   | Returned  when your request does not have valid authorization credentials.                                                                                                                          |
| Error    | Returned if you   submit  an invalid request.                                                                                                                                                       |
| NotFound | Returned when   the  gateway cannot be found.   