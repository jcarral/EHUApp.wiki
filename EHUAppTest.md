Para realizar los tests unitarios en la aplicación se han utilizado las herramientas [Jest]() y [Enzyme]().

El objetivo de los tests es comprobar que los componentes de la aplicación actuan como deben. Cada componente se entiende como una unidad única, aislada del resto de la aplicación.

## Ejemplo

```javascript
class MiComponente extends Component {
  foo = name => {
    return `Hola ${name}`;
  };
  render() {
    return (
      <View>
        {this.props.isVisible && <Bar>Foo</Bar>}
        <Text>{this.props.name}</Text>
        <Text>{this.foo()}</Text>
      </View>
    );
  }
}
```

Para probar el componente `MiComponente` se contemplan varios posibles escenarios:
1. El componente debe renderizar el componente Bar cuando isVisible es true.
2. Si la propiedad isVisible es false no se debe renderizar el componente Bar.
3. El método foo debe devolver un `Hola {nombre}`

## Estructura

Todos los tests se encuentran en la carpeta `__tests__`. Si se trata de un test de un componente se debe añadie en dentro de `__tests__/componentes/nombreComponente.js`.
