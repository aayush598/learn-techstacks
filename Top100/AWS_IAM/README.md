# AWS IAM Interview Questions and Answers

## Q1: What is AWS IAM?
**A:** AWS Identity and Access Management controls authentication and authorization for AWS services/resources. It manages users, groups, roles, policies, and permissions.

**Code:**
```bash
aws iam list-users
```

## Q2: What is a principal in IAM?
**A:** An entity that can make requests to AWS: IAM users, roles, federated users, or AWS services.

**Code:**
```text
Principal examples: IAM user, EC2 role, Lambda execution role
```

## Q3: What is an IAM user?
**A:** An identity representing a person/app with long-term credentials (password/access keys) as needed.

**Code:**
```bash
aws iam create-user --user-name dev-user
```

## Q4: What is an IAM group?
**A:** A collection of IAM users. Policies attached to group apply to all users in it.

**Code:**
```bash
aws iam create-group --group-name developers
```

## Q5: Can IAM groups be nested?
**A:** No. Groups cannot contain other groups; only users.

**Code:**
```text
Users -> Group (flat) -> Policies
```

## Q6: What is an IAM role?
**A:** An identity with permissions that can be assumed temporarily. It has no permanent password/access key by default.

**Code:**
```bash
aws iam create-role --role-name app-role --assume-role-policy-document file://trust.json
```

## Q7: IAM user vs role?
**A:** User has long-term identity/credentials for a specific person/app. Role is assumed temporarily by trusted principals and provides temporary credentials.

**Code:**
```text
Human login/long-lived identity -> user (or federation)
Service/app access -> role
```

## Q8: What is an IAM policy?
**A:** A JSON document defining permissions (Allow/Deny) for actions on resources under conditions.

**Code:**
```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:ListBucket","Resource":"arn:aws:s3:::my-bucket"}]}
```

## Q9: Managed policy vs inline policy?
**A:** Managed policies are standalone reusable policies (AWS managed or customer managed). Inline policies are embedded directly in one user/group/role.

**Code:**
```text
Reusable -> managed policy
One-off tight coupling -> inline policy
```

## Q10: AWS managed vs customer managed policy?
**A:** AWS managed policies are created/maintained by AWS. Customer managed are created/maintained by you for custom least privilege.

**Code:**
```bash
aws iam list-policies --scope AWS | head
```

## Q11: What are policy elements?
**A:** Version, Statement, Effect, Principal (in resource/trust policies), Action, Resource, Condition.

**Code:**
```text
Effect + Action + Resource + Condition
```

## Q12: What is Effect in policy?
**A:** `Allow` or `Deny`. Explicit deny always overrides allow.

**Code:**
```text
Explicit Deny > Allow
```

## Q13: What is Action?
**A:** API operations allowed/denied (e.g., `s3:GetObject`, `ec2:StartInstances`, `iam:*`).

**Code:**
```json
"Action": ["s3:GetObject", "s3:PutObject"]
```

## Q14: What is Resource?
**A:** The AWS resource ARN(s) the action applies to.

**Code:**
```json
"Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/Orders"
```

## Q15: What is Condition?
**A:** Constraints for when policy applies (IP, MFA, tags, VPC endpoint, time, org ID, etc.).

**Code:**
```json
"Condition":{"Bool":{"aws:MultiFactorAuthPresent":"true"}}
```

## Q16: What is identity-based policy?
**A:** Policy attached to IAM user/group/role defining what that identity can do.

**Code:**
```text
Attached to role/user/group
```

## Q17: What is resource-based policy?
**A:** Policy attached to resource (S3 bucket, SQS queue, Lambda, KMS key) specifying who can access it.

**Code:**
```text
S3 bucket policy, KMS key policy, SNS topic policy
```

## Q18: Identity-based vs resource-based policy?
**A:** Identity-based attached to principal. Resource-based attached to resource and can grant cross-account access with Principal element.

**Code:**
```text
Cross-account S3 access often uses bucket policy + IAM permissions
```

## Q19: What is trust policy?
**A:** Resource-based policy attached to IAM role defining who can assume the role.

**Code:**
```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
```

## Q20: What is AssumeRole?
**A:** STS API call to obtain temporary credentials for an IAM role.

**Code:**
```bash
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/AdminRead --role-session-name demo
```

## Q21: What are temporary credentials?
**A:** Short-lived credentials from STS (AccessKeyId, SecretAccessKey, SessionToken, Expiration).

**Code:**
```text
Used by roles, federation, SSO, assumed roles
```

## Q22: What is least privilege?
**A:** Grant only permissions required to perform a task, nothing more.

**Code:**
```text
Allow only s3:GetObject on specific bucket/prefix
```

## Q23: How to implement least privilege?
**A:** Start minimal, use IAM Access Analyzer/policy generation from CloudTrail, scope resources/actions, add conditions, review regularly.

**Code:**
```text
Start deny-all + add required actions/resources
```

## Q24: What is explicit deny?
**A:** A policy statement with Effect Deny. It overrides any Allow from other policies.

**Code:**
```json
{"Effect":"Deny","Action":"s3:DeleteBucket","Resource":"*"}
```

## Q25: What is implicit deny?
**A:** If no policy allows an action, it's denied by default.

**Code:**
```text
No Allow => implicit deny
```

## Q26: Policy evaluation logic?
**A:** Default deny; evaluate all applicable policies; explicit deny wins; otherwise allow if any allow exists (with boundaries/SCP conditions).

**Code:**
```text
Implicit deny -> explicit deny? deny : allow? allow : deny
```

## Q27: What is permission boundary?
**A:** Managed policy that sets maximum permissions an IAM user/role can have. It does not grant permissions by itself.

**Code:**
```text
Effective perms = identity policy ∩ permission boundary (and SCP/org constraints)
```

## Q28: Why use permission boundaries?
**A:** Delegate admin safely (e.g., devs can create roles but cannot exceed boundary).

**Code:**
```text
Prevent privilege escalation by role creation
```

## Q29: What is SCP?
**A:** Service Control Policy in AWS Organizations sets maximum permissions for accounts/OUs. It doesn't grant permissions.

**Code:**
```text
SCP denies/limits what account principals can do, even admins
```

## Q30: SCP vs IAM policy?
**A:** IAM policy grants/denies for identity in account. SCP limits available permissions at org/account/OU level.

**Code:**
```text
Need IAM allow AND SCP allows effective action
```

## Q31: What is session policy?
**A:** Policy passed when assuming role/federating to further limit session permissions.

**Code:**
```bash
aws sts assume-role --role-arn <arn> --role-session-name s1 --policy file://session.json
```

## Q32: What is IAM Access Analyzer?
**A:** Tool to identify resources shared externally and validate/generate IAM policies based on access activity.

**Code:**
```bash
aws accessanalyzer list-analyzers
```

## Q33: What is policy simulator?
**A:** Tool to test IAM policies and determine whether actions are allowed/denied.

**Code:**
```bash
aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::123:user/dev --action-names s3:ListBucket
```

## Q34: What is IAM credential report?
**A:** CSV report of account users and credential status (passwords, MFA, access keys, last used).

**Code:**
```bash
aws iam generate-credential-report
aws iam get-credential-report
```

## Q35: What is MFA?
**A:** Multi-factor authentication adds second factor for sign-in or sensitive actions.

**Code:**
```text
Password + MFA device = stronger auth
```

## Q36: How to enforce MFA?
**A:** Require MFA in IAM policy conditions for sensitive APIs or console actions.

**Code:**
```json
"Condition":{"BoolIfExists":{"aws:MultiFactorAuthPresent":"false"}}
```

## Q37: What are access keys?
**A:** Long-term credentials (access key ID + secret access key) for programmatic access. Avoid for humans when possible.

**Code:**
```bash
aws iam create-access-key --user-name dev-user
```

## Q38: Best practice for access keys?
**A:** Avoid if possible, use roles/SSO/federation; if used, rotate regularly, least privilege, never commit to code.

**Code:**
```text
Prefer IAM Role / IAM Identity Center over access keys
```

## Q39: How to rotate access keys?
**A:** Create second key, update apps, verify, deactivate old key, then delete.

**Code:**
```bash
aws iam update-access-key --user-name dev --access-key-id AKIA... --status Inactive
```

## Q40: What is root user?
**A:** Account owner identity with full access. Should not be used for daily tasks.

**Code:**
```text
Secure root: MFA, no access keys, lock away
```

## Q41: Root user best practices?
**A:** Enable MFA, no access keys, use strong password, use for only required tasks, monitor usage.

**Code:**
```text
Alert on root ConsoleLogin/any root activity
```

## Q42: What is IAM Identity Center?
**A:** AWS service (formerly SSO) for centralized workforce access to multiple accounts/apps with SSO and permission sets.

**Code:**
```text
Preferred for human access to AWS accounts
```

## Q43: IAM user vs Identity Center?
**A:** Identity Center centralizes workforce identities/federation and temp creds. IAM users are local account identities with long-term creds.

**Code:**
```text
Use Identity Center for employees
```

## Q44: What is a permission set?
**A:** Identity Center template defining permissions assigned to users/groups for specific AWS accounts.

**Code:**
```text
Permission set "ReadOnly" assigned to Dev group in Prod account
```

## Q45: What is federation?
**A:** Users authenticate with external IdP (SAML/OIDC) and receive temporary AWS access via roles.

**Code:**
```text
Corporate IdP -> SAML/OIDC -> AssumeRoleWithSAML/WebIdentity
```

## Q46: SAML vs OIDC federation?
**A:** SAML common for enterprise SSO. OIDC common for web/mobile/modern IdPs and GitHub Actions/OIDC providers.

**Code:**
```text
GitHub Actions OIDC -> assume AWS role without static keys
```

## Q47: What is web identity federation?
**A:** Exchange token from OIDC provider (Google, Cognito, GitHub) for temporary AWS credentials.

**Code:**
```bash
aws sts assume-role-with-web-identity ...
```

## Q48: What is Cognito in IAM context?
**A:** Cognito provides user identity/auth for apps and can issue tokens used to obtain AWS temporary credentials.

**Code:**
```text
Mobile app user -> Cognito -> temp AWS creds for S3 upload
```

## Q49: What is ABAC?
**A:** Attribute-based access control uses tags/attributes in policies (user tags, resource tags, request tags).

**Code:**
```json
"Condition":{"StringEquals":{"aws:ResourceTag/Project":"${aws:PrincipalTag/Project}"}}"
```

## Q50: RBAC vs ABAC?
**A:** RBAC grants by role/job function. ABAC grants based on matching attributes/tags, scaling better in large orgs.

**Code:**
```text
ABAC: same policy works for many projects via tags
```

## Q51: What is aws:PrincipalTag?
**A:** Condition key referencing tag on principal making request.

**Code:**
```text
Allow if principal tag Team=Payments
```

## Q52: What is aws:ResourceTag?
**A:** Condition key referencing tag on target resource.

**Code:**
```text
Allow EC2 stop only when ResourceTag/Env=Dev
```

## Q53: What is aws:RequestTag?
**A:** Condition key for tags supplied in request (e.g., when creating/tagging resource).

**Code:**
```text
Require tag Env on RunInstances request
```

## Q54: What is a service-linked role?
**A:** Predefined role linked to AWS service allowing it to perform actions on your behalf. Managed by service.

**Code:**
```bash
aws iam create-service-linked-role --aws-service-name elasticbeanstalk.amazonaws.com
```

## Q55: What is PassRole?
**A:** IAM permission allowing a principal to pass a role to an AWS service (e.g., EC2, Lambda, ECS). Sensitive and should be restricted.

**Code:**
```json
{"Effect":"Allow","Action":"iam:PassRole","Resource":"arn:aws:iam::123:role/MyServiceRole"}
```

## Q56: Why is PassRole dangerous?
**A:** If overly broad, user can pass powerful role to service and indirectly gain elevated permissions.

**Code:**
```text
Restrict iam:PassRole to specific role ARNs + condition iam:PassedToService
```

## Q57: What is iam:PassedToService condition?
**A:** Condition limiting which service a role can be passed to.

**Code:**
```json
"Condition":{"StringEquals":{"iam:PassedToService":"ecs-tasks.amazonaws.com"}}
```

## Q58: What is NotAction/NotResource?
**A:** Policy elements that match everything except specified actions/resources. Use carefully.

**Code:**
```json
"Effect":"Deny","NotAction":["iam:*"],"Resource":"*"
```

## Q59: What is wildcard in IAM?
**A:** `*` matches any characters. Useful but risky if too broad.

**Code:**
```text
s3:* on * is too broad; prefer specific actions/resources
```

## Q60: What is policy version?
**A:** `2012-10-17` is current IAM policy language version. Include it.

**Code:**
```json
"Version":"2012-10-17"
```

## Q61: What is IAM role chaining?
**A:** Assuming a role from another assumed role session. Chained sessions have reduced max duration limits.

**Code:**
```text
User -> Role A -> Role B (chained session)
```

## Q62: Max session duration for roles?
**A:** Configurable up to role/session limits (commonly up to 12 hours depending on role settings and method).

**Code:**
```bash
aws iam update-role --role-name app-role --max-session-duration 3600
```

## Q63: What is STS GetCallerIdentity?
**A:** Returns account, user/role ARN, and principal ID of current credentials. Useful for debugging auth.

**Code:**
```bash
aws sts get-caller-identity
```

## Q64: How to debug AccessDenied?
**A:** Check identity (STS), policy simulator, CloudTrail event, SCPs, permission boundaries, resource policy, explicit denies.

**Code:**
```bash
aws sts get-caller-identity
```

## Q65: Common causes of AccessDenied?
**A:** Missing allow, explicit deny, SCP deny, boundary limit, wrong resource ARN, missing condition (MFA/tag), wrong region, resource policy denies.

**Code:**
```text
Check all policy layers, not just IAM role policy
```

## Q66: What is IAM policy condition for source IP?
**A:** Use `aws:SourceIp` to allow requests only from specific IP ranges (works in some contexts).

**Code:**
```json
"Condition":{"IpAddress":{"aws:SourceIp":"203.0.113.0/24"}}
```

## Q67: What is VPC endpoint condition?
**A:** `aws:SourceVpce` restricts access to requests coming through specific VPC endpoint.

**Code:**
```json
"Condition":{"StringEquals":{"aws:SourceVpce":"vpce-1a2b3c"}}
```

## Q68: What is MFA delete in S3 related to IAM?
**A:** S3 MFA delete requires MFA for versioned bucket delete operations; IAM policy may also require MFA.

**Code:**
```text
Sensitive delete actions protected by MFA + policy
```

## Q69: What is IAM role for EC2 instance profile?
**A:** Instance profile wraps role so EC2 can assume it and provide temp creds via IMDS.

**Code:**
```bash
aws iam create-instance-profile --instance-profile-name MyProfile
aws iam add-role-to-instance-profile --instance-profile-name MyProfile --role-name MyRole
```

## Q70: How Lambda gets permissions?
**A:** Lambda execution role assumed by Lambda service grants permissions to logs and other AWS resources.

**Code:**
```json
"Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"
```

## Q71: What is cross-account access?
**A:** Allow principal in Account A to access resources or assume role in Account B using trust/resource policies and IAM permissions.

**Code:**
```text
Account A user assumes role in Account B
```

## Q72: How to set up cross-account role?
**A:** Create role in target account with trust policy for source account principal; grant AssumeRole in source account.

**Code:**
```text
Target trust policy + source IAM Allow sts:AssumeRole
```

## Q73: What is confused deputy problem?
**A:** A service with broad permissions is tricked into acting on behalf of unauthorized party. Mitigate with `aws:SourceArn`/`aws:SourceAccount` conditions.

**Code:**
```json
"Condition":{"StringEquals":{"aws:SourceAccount":"123456789012"}}
```

## Q74: What is `aws:SourceAccount`?
**A:** Condition key used to limit which account can invoke/use service integrations.

**Code:**
```text
Prevent cross-service confused deputy
```

## Q75: What is `aws:SourceArn`?
**A:** Condition key restricting which source resource can trigger/assume/invoke in service trust/resource policies.

**Code:**
```text
Allow only specific S3 bucket to invoke Lambda
```

## Q76: What is IAM Access Analyzer policy validation?
**A:** Checks policy grammar and security warnings and gives recommendations.

**Code:**
```text
Use before deploying policies in production
```

## Q77: What is unused access analyzer?
**A:** Finds unused IAM roles/access keys/permissions to tighten least privilege.

**Code:**
```text
Remove unused admin permissions
```

## Q78: What is IAM last accessed info?
**A:** Shows when services/actions were last used by a principal to help remove unused permissions.

**Code:**
```bash
aws iam generate-service-last-accessed-details --arn arn:aws:iam::123:role/app-role
```

## Q79: How to disable inactive IAM users/keys?
**A:** Use credential report to find inactive creds, disable keys, remove passwords, or delete unused users.

**Code:**
```bash
aws iam list-access-keys --user-name dev-user
```

## Q80: What is password policy?
**A:** Account-level policy for IAM user passwords (length, complexity, rotation, reuse prevention).

**Code:**
```bash
aws iam update-account-password-policy --minimum-password-length 14 --require-symbols --require-numbers --require-uppercase-characters --require-lowercase-characters
```

## Q81: Does password policy apply to root?
**A:** No, IAM account password policy applies to IAM users, not root account user.

**Code:**
```text
Root secured separately with MFA/strong password
```

## Q82: What is IAM policy size limit consideration?
**A:** Managed policies and inline policies have size/attachment limits; use modular policies and roles thoughtfully.

**Code:**
```text
Large policies may hit IAM size limits
```

## Q83: What is SCP allowlist vs denylist strategy?
**A:** Denylist allows all except blocked actions. Allowlist denies all except explicitly allowed services/actions (stricter).

**Code:**
```text
Allowlist SCP is strong for locked-down orgs
```

## Q84: How do SCPs affect management account?
**A:** SCPs do not restrict the management account in the same way as member accounts; best practice avoid workloads in management account.

**Code:**
```text
Don't run prod workloads in org management account
```

## Q85: What is IAM condition key `aws:RequestedRegion`?
**A:** Restrict API calls to specific regions.

**Code:**
```json
"Condition":{"StringEquals":{"aws:RequestedRegion":["us-east-1","eu-west-1"]}}
```

## Q86: How to deny disabling CloudTrail via IAM/SCP?
**A:** Deny `cloudtrail:StopLogging` and `cloudtrail:DeleteTrail` actions in SCP.

**Code:**
```json
{"Effect":"Deny","Action":["cloudtrail:StopLogging","cloudtrail:DeleteTrail"],"Resource":"*"}
```

## Q87: How to require tagging on resource creation?
**A:** Use condition on create action requiring RequestTag keys.

**Code:**
```json
"Condition":{"StringLike":{"aws:RequestTag/Env":["dev","prod"]}}
```

## Q88: What is IAM role for GitHub Actions OIDC?
**A:** Create OIDC provider and role trust policy allowing GitHub repo/branch subject to assume role without static AWS keys.

**Code:**
```json
"Condition":{"StringLike":{"token.actions.githubusercontent.com:sub":"repo:org/repo:ref:refs/heads/main"}}
```

## Q89: Why OIDC for CI/CD?
**A:** Eliminates long-lived access keys, uses short-lived credentials, and scopes trust to repo/workflow.

**Code:**
```text
GitHub Actions -> OIDC JWT -> AssumeRole -> temp creds
```

## Q90: What is break-glass access?
**A:** Emergency privileged access process with tight controls, MFA, monitoring, and approval/audit.

**Code:**
```text
Break-glass role rarely used, heavily monitored
```

## Q91: How to monitor IAM changes?
**A:** CloudTrail alerts for CreateUser, CreateAccessKey, AttachRolePolicy, PutRolePolicy, AssumeRole anomalies.

**Code:**
```text
CloudTrail + EventBridge + SNS for IAM-sensitive actions
```

## Q92: What is IAM best practice for humans?
**A:** Use federation/Identity Center, MFA, no long-lived keys, least privilege permission sets.

**Code:**
```text
Human -> SSO -> temp creds
```

## Q93: What is IAM best practice for workloads?
**A:** Use IAM roles, least privilege, scoped trust policies, external ID/source conditions when needed.

**Code:**
```text
EC2/ECS/Lambda/EKS workload role
```

## Q94: IAM interview summary?
**A:** IAM is policy-based access control. Master evaluation logic, roles/trust policies, least privilege, SCPs/boundaries, federation, and troubleshooting AccessDenied.

**Code:**
```text
Who (principal) can do what (action) on which resource under which conditions
```
## Q95: What is `sts:TagSession`?
**A:** Permission/condition related to tagging sessions when assuming roles. Useful for ABAC in federated/role sessions.

**Code:**
```json
"Action":"sts:TagSession"
```

## Q96: What is external ID in role trust?
**A:** A shared secret condition used in third-party cross-account access to mitigate confused deputy risk.

**Code:**
```json
"Condition":{"StringEquals":{"sts:ExternalId":"MyExternalId123"}}
```

## Q97: What is condition key `aws:SecureTransport`?
**A:** Requires requests over HTTPS/TLS (common in S3 bucket policies).

**Code:**
```json
"Condition":{"Bool":{"aws:SecureTransport":"false"}}
```

## Q98: Deny non-TLS S3 access example?
**A:** Use bucket policy deny when aws:SecureTransport is false.

**Code:**
```json
{"Effect":"Deny","Principal":"*","Action":"s3:*","Resource":["arn:aws:s3:::b","arn:aws:s3:::b/*"],"Condition":{"Bool":{"aws:SecureTransport":"false"}}}
```

## Q99: What is IAM role session name useful for?
**A:** Helps trace who assumed a role in logs (CloudTrail) by session identifier.

**Code:**
```bash
aws sts assume-role --role-arn <arn> --role-session-name aayush-debug-session
```

## Q100: Common IAM anti-patterns?
**A:** Using root daily, long-lived keys, wildcard admin policies, no MFA, no boundaries/SCPs, shared users, and ignoring AccessDenied audit trails.

**Code:**
```text
Avoid: Action:* Resource:* on human long-term keys
```
