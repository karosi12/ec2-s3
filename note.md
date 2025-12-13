# Test access to my-ec2-instance-bucket-c2685515 bucket, run below command in the instance

aws s3 ls s3://your-bucket-name


/home/ubuntu/text.txt

aws s3 cp /home/ubuntu/text.txt s3://my-ec2-instance-bucket-6b545a0e

aws s3 ls s3://my-ec2-instance-bucket-c30030ca 
aws s3 rm s3://my-ec2-instance-bucket-c30030ca --recursive
aws s3 rb s3://my-ec2-instance-bucket-c30030ca --force