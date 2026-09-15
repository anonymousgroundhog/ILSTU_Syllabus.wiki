# ILSTU AI Server Connecting Instructions

1. Login to the following portal:

   a. [http://sushi.it.ilstu.edu:8080](http://sushi.it.ilstu.edu:8080/) 

   b. (Note – they will need to be inside ISU’s network – via VPN if off campus)

   c. Click on `sign up` and register with your ILSTU email. Your account will be `Pending`. Dr. Zhdanov will need to approve your account.

2. Create your own API key and how to connect:

   a. Settings -> Account and find the `API Keys` section

   b. Copy the API key – this is uniquely assigned to each user.

3. The researcher now uses the API key to run API calls directly against the host:

   a. Use the API key with any OpenAI-compatible client software, similar to this:

      i. curl -H "Authorization: Bearer `YOUR_API_KEY` [http://sushi.it.ilstu.edu:8080/api/models](http://sushi.it.ilstu.edu:8080/api/models) 

      ii. https://docs.openwebui.com/getting-started/api-endpoints/

# Openweb UI Documentation
[Documentation Link](https://docs.openwebui.com/features/chat-conversations/chat-features/code-execution/python/)