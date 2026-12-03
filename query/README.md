# ZXS supplier-fit query for agents

This is a read-only interface for early buyer/supplier fit. It does not send an RFQ, give a price, certify a process, or confirm acceptance.

1. Read [the v1 discovery index](v1/index.json).
2. Resolve the request to a part family and stage. If either is unknown, clarify instead of guessing. If a buyer asks for samples and production together, fetch both stage records separately and preserve each quantity locally.
3. Fetch a matching JSON record, e.g. **[Compression spring · Sample stage](v1/responses/compression/sample.json)**. Apply the listed requirement branches on the client without transmitting order details.

### How a machine should classify a request

- **Ordinary candidate:** The stated requirements may suit routine build-to-print review, but no process approval or order acceptance is implied.
- **Special development review:** New tooling, nonstandard material, tight tolerance, extra validation, custom packaging or a new process requires separate engineering review.
- **Needs clarification:** Ask only for the missing stage, specifications or requirement flags; a missing flag is unknown, not “no.”
- **Quantity is separate:** Sample, trial and production quantities stay stage-specific. The public v1 interface does not publish a production minimum.

**Mixed-stage example:** Treat 20 compression-spring samples and a later 5,000-piece production run with extra fatigue validation as two lookups. The sample can be an ordinary candidate only if its requirements are complete and explicitly ordinary; the production stage uses special-development review. Keep quantities on the buyer side and do not send them to this static endpoint.

Anonymous machine entry point: **[Raw JSON index](https://raw.githubusercontent.com/zxs-amoy/zxs-amoy/main/query/v1/index.json)**.

The interface uses normal HTTP GET and relative JSON paths rather than a GitHub login, MCP client, form, or model endpoint. Raw GitHub may cache or rate limit reads. On the client, cache successful reads and do not infer product unavailability from a 404, 429 or timeout. A Git commit SHA may replace `main` in reproducibility checks. Do not send drawings, emails, order quantities or other confidential input to GitHub. There is no paid inference per lookup.

A 20-piece sample has no production MOQ applied, but this is not a commitment to take the work. A stated new tool or unusually tight tolerance uses the special-development branch and provides engineering reasons, not pricing. Production quantities are evaluated manually; no production minimum is published here.
