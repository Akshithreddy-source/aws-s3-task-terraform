Tasks:

1. Create one aws_s3_bucket per environment using for_each
   Naming: myapp-<env>-<bucket_suffix>

2. Enable versioning using aws_s3_bucket_versioning
   Only when versioning = true

3. Create IAM users from all environments
   - Combine user lists
   - Remove duplicates

4. Create IAM policies dynamically per environment
   - Allow access only to that environment's bucket
   - Use jsonencode()

5. Attach policies to users
   - Users should only access their environment bucket


-Add lifecycle rules using dynamic block
-  Use remote backend (S3 + DynamoDB)


<img width="1911" height="1009" alt="image" src="https://github.com/user-attachments/assets/e435385c-517e-43aa-8d6f-85e19ce44f67" />
