# CloudFront flat-rate Free plan for portfolio.jamesickes.info

The portfolio's CloudFront distribution was set up in the AWS console, not in
code, so this page lists the console steps to put it on the flat-rate **Free**
plan ($0 a month, no overage charges, WAF included).

## 1. Check there's a Free plan slot

An AWS account can have at most **3** Free plans. The Princess Dragon Slayer,
Squish & Shush and Rainbow Bakery Terraform each turn one on. If this
distribution is in the same account, pick one:

- Leave the portfolio on pay-as-you-go. Its traffic fits in CloudFront's
  always-free monthly allowance (1 TB, 10M requests), so it costs nothing, but
  there's no cap if a bot floods it.
- Turn one game's plan off (`enable_flat_rate_plan = false` in its Terraform)
  and use the slot here.
- Use the Pro plan for the portfolio ($15 a month).

If the portfolio lives in a different AWS account, it has its own 3 slots.

## 2. Make the distribution eligible

The plan rejects legacy cache settings and origin access identities (OAI).

1. CloudFront console > the portfolio distribution > **Behaviors** > edit the
   default behavior.
2. Under cache key and origin requests, choose the cache policy option and
   select **CachingOptimized**. Leave the origin request policy empty.
3. Response headers policy: none, or **SecurityHeadersPolicy**. Custom policies
   need the Business plan.
4. If the origin uses an OAI, switch it to origin access control (OAC) first.
   The S3 website endpoint as a custom origin is fine.
5. Save and wait until the distribution shows **Deployed**.

CachingOptimized keeps a 1-day default TTL when files carry no
`Cache-Control`, so the "up to 24 hours" note in the README still holds, and
invalidations work as before.

## 3. Subscribe

On the distribution's page, open the pricing plan settings (AWS calls this
**Manage plan**) and pick **Free**. The plan needs a WAF web ACL of its own on
the distribution; the console offers to create one. Keep it to at most 5 rules,
for example the Amazon IP reputation list and a per-IP rate limit.

## Free plan limits that matter here

- 1M requests and 100 GB a month. Past that there's no charge, but AWS may
  slow delivery. A static portfolio is far below both.
- No CloudFront access logs or WAF request logs on Free.
- The web ACL can't be detached while the plan is on, and the distribution
  can't be deleted until the plan is cancelled. A Free plan cancels at once.
- Accounts still on the AWS Free Tier can't use flat-rate plans.

## Still open

The plan doesn't change who can read the bucket. The upload Lambda sets every
object to `public-read`, so the files are also reachable straight from S3,
around CloudFront and its firewall. Making the bucket private with OAC is a
separate change.
