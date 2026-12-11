.. _aws_howtos:

.. admonition:: Intended audience
   :class: important

   sysadm staff members

Amazon Web Services howtos
==========================

Creating a token to access a private dataset on S3
--------------------------------------------------

Create a new user:

- go to `AWS console > IAM > IAM users <https://us-east-1.console.aws.amazon.com/iam/home#/users>`_
- click "Create user"
- pick a name. For example a username if it's for an individual, or ``staging-*``/``prod-*`` for services
- click "Next" (confirms the username), "Next" (don't add to any group), "Create user" (confirms)
- You're back to the list of IAM users. Click "View user" on the green banner (or click the new user's name in the list)
- Click "Create access key"
- Click any item in the list, it doesn't matter (except maybe "Application running on an AWS compute service"), then "Next"
- Click "Create access key"
- Copy the access key and Secret key where they will be used. For example in :file:`~/.aws/credentials` for a user::

      [prod]
      region=us-east-1
      aws_access_key_id = ...
      aws_secret_access_key = ...
- Click "Done" then "Continue"
- You're back to the user. Copy the user's ARN (top left), it looks like ``arn:aws:iam::............:user/.......``

Give the user permission:

- go to `AWS console > S3 > softwareheritage > Permissions <https://us-east-1.console.aws.amazon.com/s3/buckets/softwareheritage?region=us-east-1&tab=permissions>`_
- In "Bucket policy", click "Edit".
- In the policy, look at the statement(s) that restricts access to the dataset(s) you want to give access to.
- Add the user's ARN (which you copied previously) to the list in the ``Condition > ArnNotEquals > aws:PrincipalArn``
  block (ie. the list of users not affected by the "Deny" statement
- Click "Save changes"
