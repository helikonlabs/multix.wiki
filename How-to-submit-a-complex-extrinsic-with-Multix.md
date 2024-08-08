If Multix interface doesn't allow you to craft a manual transaction as complex as you want. There is still a way to make your life easier.

Multix allows you to import an extrinsic that you have created on Polkadot.js/apps and it will automatically take care of wrapping it with the multisig and eventually proxy. Also thanks to the way Multix works, the signatories will be able to review the call. Here is how it goes:

## 1. Create the extrinsic on Polkadot.js/apps

Note that **you do not need to care about the sender here** you can use any account.  
Head to [Polkadot.js.org/apps > Developer > Extrinsics](https://polkadot.js.org/apps/#/extrinsics) and craft your transaction. E.g if you want to create a batch, you can do it directly. Again, there is absolutely no need to mention the multisig, a proxy or anything. Just focus on the call you want to make.

![image](https://github.com/ChainSafe/Multix/assets/33178835/cdd6f525-e08c-445d-b989-a1083d86a972)

## 2. Copy the "encoded call data"

This call data is the information about the call itself, it does not contain the sender. Make sure to copy the "encoded call data", **not the encoded call hash**.

## 3. Go to Multix

Go to [Multix](https://multix.chainsafe.io). Make sure you have selected the right network and multisig account you want to make this call from.

## 4. Use the previously copied call data

Click on "New Transaction"

![image](https://github.com/ChainSafe/Multix/assets/33178835/62557fc9-e9e8-42d4-95f0-c1919dcd50d8)


Select in transaction type: "From call data"

![image](https://github.com/ChainSafe/Multix/assets/33178835/de458ad8-fd98-4286-9f3e-81e861db0a8b)

Then you can paste the call data that you copied earlier. This call will be decoded.

![image](https://github.com/ChainSafe/Multix/assets/33178835/bc2bd0ec-6e17-4594-a0d8-df349b6fdb5d)

## 5. Review and submit :tada: 

Make sure to select the correct proxy/multisig and signatory that you want to send your transaction with.
Multix will make sure to wrap your call with the right multisig/proxy call.

You can now send it, it will appear in a few second and other signatories will be able to review it.