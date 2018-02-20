## Usage

#### Import modules
```js
import { MAS, MASdevice, MASUser } from 'react-native-ca-mas';

```

#### MAS.debug(): void
```js
MAS.debug()
```

#### MAS.getState(): Promise
```js
MAS.getState()
.then((t) => console.log('state:', t))
.catch((e) => console.log('state error:', e))
```

#### MAS.isAuthenticationListenerRegistered(): Promise
```js
MAS.isAuthenticationListenerRegistered()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MAS.invoke(path: string[, options: object]): Promise
```js
MAS.invoke(path: string, {
  method: string, // default: 'GET'
  headers: object, // default: null
  body: object, // default: null
})
```
```js
MAS.invoke('/foo', {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
  },
  body: {
    foo: 123,
  }
})
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.deregister(): Promise\<void\>
```js
MASUser.deregister()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.getIdentifier(): Promise\<string\>
```js
MASUser.getIdentifier()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.isRegistered(): Promise\<boolean\>
```js
MASUser.isRegistered()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASDevice.resetLocally(): void
```js
MASUser.resetLocally()
```

#### MASUser.getCurrentUser(): Promise
```js
MASUser.getCurrentUser()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASUser.getAuthCredentialsType(): Promise
```js
MASUser.getAuthCredentialsType()
.then(res => console.log(res))
.catch(error => console.log(error))
```

#### MASUser.login(username: string, password: string): Promise
```js
MASUser.login('mark', 'dadada')
.then(res => console.log(res))
.catch(error => console.log(error))
```
