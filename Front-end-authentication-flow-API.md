Everything authentication related is done on the client side of the NextJS application. A global React context wraps the whole application, providing everything needed to interact with the authentication flow.

# useSession hook

To make use of authentication facilities, you should call the `useSession` custom hook. As its name implies, it can only be used inside React components since it's itself a React hook.

**Important note**: `useSession` can be used from any React component. Note that if the component is not requesting authentication to render (see managing page authentication) you will be able to go through the different [authentication states](#getting-authentication-state).
If however, the component requests authentication, **you're guaranteed** that the user will be non-null when `useSession` is executed the first time.

## Getting logged user data

To get the currently logged in user, simply destructure the user property of the value returned by `useSession`.
```ts
const { user } = useSession();
```

You will get the currently logged in user if there is one, or `null` if no one is authenticated.

## Getting authentication state

The **authentication state** describes where we are in the authentication process. It can take three main values: `authenticated`, `unauthenticated` and `loading`.
To get it, simply destructure the `state` member of the value returned by the `useSession` hook.

```ts
const { state } = useSession();

if (state === 'unauthenticated') {
  console.log('Oh no! :(');
}
```

# Requesting authentication to render a page

You can add a special property to a page to make it requests successful authentication to render.
As an example:

```tsx
const MyPage: NextPageWithLayout = () => {
  const { user, state } = useSession(); /* user will always be non-null and state set to 'authenticated' */

  return (<h1>If you are here, then you're authenticated!</h1>)
}

MyPage.authConfig = true;
```
