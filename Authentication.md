In order to do Xbox API calls, *xbox.com* uses an authentication token. It actually stores the *OAuth token* in the cookies. As we call the Xbox APIs we also need the *OAuth token*.

Follow the instructions bellow to retrieve and grab that token:

1) Sign in to [https://www.xbox.com/en-US/play](https://account.xbox.com/account/signin?returnUrl=https%3A%2F%2Fwww.xbox.com%2Fen-US%2Fplay&ru=https%3A%2F%2Fwww.xbox.com%2Fen-US%2Fplay).
2) Once you sign in, open your browser devtools. If you are using *Chrome* press `F12`.
3) On the devtools, you need to find the cookie holding the OAuth token. In *Chrome*, click on `Application` tab. In the left pannel go to `Cookies` in the `Storage` section and select `https://www.xbox.com`.
4) Search for entry `XBXXtkhttp://gssv.xboxlive.com/` and select it.
5) Now you can see the Cookie value, make sure you have `Show URL decoded` checked.
6) Copy the `Token` value and authenticate your client.