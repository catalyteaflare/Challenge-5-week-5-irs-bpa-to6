# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in
*filing_status: required
*wages_amt: required
*taxable_interest_amt: required
*other_income_amt: required
*total_income: required
*agi_amt: required
*deduction_amt: required
*deduction_missing: required
*total_tax_amt: required
*withholding_amt: required
*tax_to_agi: required
*deduction_to_agi: required


## Back on success

Status 200 is success. The score is found in the first value under predictions (r.json()["predictions"][0]), and can be "yes" or "no".

## Back on failure

Status 401 and 403 are refused call
requests.exceptions.Timeout is when no answer comes back within 30 seconds
Status 400 is bad request
Get_score returns "no score now" for all 3 failures.