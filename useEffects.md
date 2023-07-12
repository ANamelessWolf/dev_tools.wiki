### Ejemplos

Se puede usar para validación, utilizando un efecto de bouncing que evita generar múltiples peticiones. Para este ejemplo se tienen dos variables de tipo `useState` que se actualizan en un formulario cada vez que un usuario comienza a ingresar texto. `useEffect` permitirá validar con un `timer` los datos ingresados unicamente cuando el usuario deje de escribir.

```jsx
const [enteredEmail, setEnteredEmail] = useState("");
const [enteredPassword, setEnteredPassword] = useState("");

  useEffect(() => {
    const identifier = setTimeout(() => {
      setFormIsValid(
        enteredEmail.includes("@") && enteredPassword.trim().length > 6
      );
    }, 500);
    return () => {
      //Esta función se ejecuta en la segunda vez que se accede al useeffect
      clearTimeout(identifier);
    };
  }, [enteredEmail, enteredPassword]);
```

Otro ejemplo es usarlo para ejecutar código unicamente al inicio que se cargaron todos los componentes, para esto se usa un `useEffect` con un arreglo vació.

```jsx
  useEffect(() => {
    console.log("Al inicio del useEffect");
  }, [] );
```

