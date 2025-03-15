<h1>Project-1-Part-2</h1>

<h1>To build Docker container</h1>
docker build -t namanrajani/react_app:v2<br/>
docker push namanrajani/react_app:v2

<h3>EC2 instances</h3>
<a href="https://15.206.159.212/">EC2</a>

![WhatsApp Image 2025-03-13 at 09 32 29](https://github.com/user-attachments/assets/ad9a64c6-c325-4695-a307-44d2eb6804ab)

![WhatsApp Image 2025-03-13 at 09 32 24](https://github.com/user-attachments/assets/81ee831d-9aea-4e93-a315-13f35549c1ca)

<h1>Project-1-Part-3</h1>

<h3>S3 Bucket</h3>
<a  href="https://project1-static-buiild-cs651.s3.ap-south-1.amazonaws.com/index.html">S3</a>

![WhatsApp Image 2025-03-13 at 10 16 04](https://github.com/user-attachments/assets/f0356ce2-7d9a-44e4-85fb-4910f0abd23e)

<h3>Website image</h3>

![WhatsApp Image 2025-03-13 at 09 32 21](https://github.com/user-attachments/assets/dd623586-461b-4110-a8d7-348fa34816d8)

<h2>Youtube link (part 1 and 2)</h2>: <a href="https://youtu.be/BQQZE2v3u3c?si=FwiwCHhT9oxx4VD8">Youtube<a/>

<h1>Special Issue 1 and 2</h1>
<b>Special Issue 1:</b><br/>
When an EC2 instance is stopped, any data stored on the instance's local storage (instance store) is lost permanently. On the other hand, if you're using Amazon Elastic Block Store (EBS) volumes, the data will remain intact and can be attached to a different instance.
 To prevent data loss when terminating an EC2 instance, you can "freeze" the instance and create an Amazon Machine Image (AMI) of it. This process essentially takes a snapshot of your current instance, enabling you to restore it later. Once the AMI is created, it can be exported to an Amazon S3 bucket for storage. While creating the AMI is typically free, storing the image incurs a charge. According to the AWS pricing calculator, the cost for Amazon S3 storage is $0.023 per GB for the first 50 GB. The total cost will depend on the size of the AMI image. If both your EC2 instance and S3 bucket are within the same region, transferring data between them will incur no extra charges.<br/>
<b>Special Issue 2:</b><br/>
Rebooting an EC2 instance results in a change of the instance’s public IP address. This means users who need to access the instance will have to connect using the new IP address. However, if you assign an Elastic IP (EIP) to your instance, the public IP address will remain the same, even if the instance is rebooted. The cost for using an Elastic IP is $0.005 per hour, as outlined by the AWS pricing calculator. This service can be configured within the Learner Lab.
