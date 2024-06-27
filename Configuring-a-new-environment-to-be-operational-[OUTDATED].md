After you provision a new environment, you should do some configurations before your environment is operational. Here are some instructions to follow.

## Connect your environment to the appropriate Swan environment

You can follow the official Swan docs here : [https://docs.swan.io/guide/use-our-api](https://docs.swan.io/guide/use-our-api) to get the `CLIENT_ID` and the `CLIENT_SECRET` and use them to provision compute stack as shown [here](https://github.com/b-partners/bpartners-api/wiki/WI:-provision-a-new-environment#provision-compute-stack).

## Configure the appropriate Swan environment


1. By default, there is no account and account holder for the user, so you should create these, by the onboarding process. The onboarding process can be done using the public URL of Swan present in the **Settings > Onboarding** or by using the onboarding process in our application.

2. After the onboarding process, the verification status of an account holder is `NOT_STARTED` if the supporting docs are not provided and `PENDING` when they are, by default. Until it does not pass to the status `VERIFIED` the user can not performs actions. From the sandbox, we can use the `Event simulator` present in the `Developers` tab, to change the verification status of an account holder by providing its ID, to `VERIFIED`.

3. Now that your account holder is correctly configured, you can simulate incoming transactions in the `Event simulator > SEPA Credit Transfer > Receive an incoming transfer`.
To simulate an outgoing transaction, you should go the Web Banking sandbox, present in `Settings > Web banking` then makes a new transfer to a fictitious customer. When it's done, you can simulate the booking of this transaction by the fictitious customer in the `Event simulator > SEPA Credit Transfer > Book an outgoing transfer`.