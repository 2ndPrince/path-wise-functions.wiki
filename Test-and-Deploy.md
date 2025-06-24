## Build and local emulator
```
cd functions/
npm run serve
```

## Deploy
```
firebase deploy --only functions
```

or

```
firebase deploy --only functions:addMessage,functions:makeUppercase
```

## Reference
* https://firebase.google.com/docs/functions/manage-functions?gen=2nd#deploy-functions