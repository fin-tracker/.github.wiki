## Follow the instruction to setup monobank transaction listener

1. **Get your Monobank token**

Go to https://api.monobank.ua/ and scan the QR code like below.

![image](https://user-images.githubusercontent.com/30747221/179777725-e68eb88b-e479-4f6c-b594-f60e5a768f03.png)

***

Verify it using your mono application then copy your token.

![image](https://user-images.githubusercontent.com/30747221/179779963-60e2313e-5aa1-4089-ae2c-3522c34284c4.png)

***

2. **Send an HTTP post request to Monobank API**

Go to https://reqbin.com/ paste https://api.monobank.ua/personal/webhook to URL input (HTTP method must be POST), add HTTP body in **Content** tab:

`{
    "webHookUrl": "https://fintracker-app.herokuapp.com/api/Transaction/monobank/{your_fintrackerapp_user_id}?cid=bnzg5iJfSFj5iUtds8WVdGu37TTRFxJu"
}`

You have to replace **{your_fintrackerapp_user_id}** with your own userId that's stored in application token claims!

![image](https://user-images.githubusercontent.com/30747221/179782800-176f9c90-f8b7-431c-a453-dc3bd7734e94.png)

***


Then switch on **Headers** tab, add  `X-TOKEN: {your_monobank_token}` same to content you have to replace **{your_monobank_token}** with your own monobank token that you've already copied!

![image](https://user-images.githubusercontent.com/30747221/179782704-c2459dec-1583-4969-8eba-fa91d0126409.png)

***

Finally, just click on **SEND** button!
