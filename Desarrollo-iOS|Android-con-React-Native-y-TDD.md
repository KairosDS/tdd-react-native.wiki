Construir una aplicación <span style="color: #ff8300">React Native</span> siguiendo la metodología <span style="color: #ff8300">TDD</span> es terriblemente sencillo, terriblemente divertido y terriblemente efectivo. En este tutorial se va mostrar tanto la descarga y puesta en marcha de un proyecto React Native como el ciclo de desarrollo mediante TDD para construir una aplicación iOS/Android.

<h3 style="margin-top: 36px">El entorno</h3>
Para seguir este tutorial tan solo necesitas un entorno de desarrollo JavaScript y tener Git y Node.js instalados. Si deseas probar la aplicación en un dispositivo iOS/Android (ya sea un emulador o un dispositivo físico) necesitarás instalar y configurar herramientas adicionales, como XCode y/o Android Studio.

<blockquote>Para configurar un entorno 100% funcional puedes seguir la guía oficial de puesta en marcha de React Native:

<a href="https://facebook.github.io/react-native/docs/getting-started.html">https://facebook.github.io/react-native/docs/getting-started.html</a>
</blockquote>

<h3 style="margin-top: 36px">Las herramientas</h3>
Las herramientas de testing que vamos a usar son:
<ul>
 	<li>Jest como <em>test runner</em></li>
 	<li>Enzyme como <em>testing utility</em></li>
 	<li>Chai como <em>assertion utility</em></li>
</ul>

<blockquote>Aunque no es estrictamente necesario, se recomienda tener unas nociones básicas de dichos frameworks para seguir este tutorial (ya que no vamos a entrar en detalles sobre su sintaxis y uso). Puedes encontrar toda la información necesaria para sacar el máximo de ellos en:

<a href="https://facebook.github.io/jest/docs/en/getting-started.html">https://facebook.github.io/jest/docs/en/getting-started.html</a>
<a href="http://airbnb.io/enzyme/docs/api/index.html">http://airbnb.io/enzyme/docs/api/index.html</a>
<a href="http://chaijs.com/api/bdd">http://chaijs.com/api/bdd</a></blockquote>

<h3 style="margin-top: 36px">La aplicación</h3>
La aplicación que vamos a desarrollar es un simple contador con un botón que lo incrementará con cada pulsación y otro botón que lo reiniciará. La idea es abstraernos de problemas de negocio e interfaces de usuario complejos y centrarnos en como aplicar TDD al crear aplicaciones React Native (de hecho la forma de aplicar la metodología es similar independientemente del lenguaje/framework con el que estemos trabajando, por lo que si nunca has realizado TDD este puede ser un buen punto de partida).

Puedes clonar el proyecto finalizado desde:

<code>git clone git@github.com:KairosDS/tdd-react-native.git</code>

De manera adicional, al iniciar las secciones técnicas del tutorial se indicará como descargar la versión correspondiente a los tests y código implementados hasta ese momento, de manera que puedas <em>trastear</em> e implementar en cualquier momento del desarrollo tus propias y locas ideas.

Para terminar de configurar el proyecto, entra en el directorio recién clonado y ejecuta:

<code>npm install</code>

Si has configurado un entorno de desarrollo 100% funcional, puedes probar la aplicación ejecutando <code>react-native run-ios</code> para lanzarla en el emulador de XCode y/o <code>react-native run-android</code> para lanzarla en el emulador de Android Studio.

<blockquote>Una vez lanzado el emulador, puedes refrescar la aplicación y ver cualquier cambio que hayas hecho en el código pulsando <em>Cmd+R</em> en iOS o <em>R+R</em> en Android</blockquote>

<h3 style="margin-top: 36px">El código</h3>
Los comandos a introducir en el terminal, así como la salida de éste se mostrarán con es <code>monospace</code>.

Los tests y código ya implementados se mostrarán con fuente <code style="color: black;background-color: #f5f5f5">monospace</code>, mientras que los cambios a implementar se mostrarán con fuente <code style="color: black;background-color: #f5f5f5"><b>monospace bold</b></code>.

Los tests y código modificado y/o eliminado (para ser más precisos <em>cualquier indicador de que antes estuvo allí</em>) se omitirán, pero se dará el contexto suficiente para entender el cambio.

<h3 style="margin-top: 36px">Arrancando</h3>

Ya has descargado el proyecto. Tus dedos están ansiosos por empezar a implementar tests y código siguiendo el ciclo ROJO -&gt; VERDE -&gt; REFACTOR que tanto nos gusta a los adictos al TDD. Pero antes es preciso asegurarnos de que tu entorno está listo y todo funciona correctamente:

<code>npm test</code>

Tras apenas unos segundos de ejecución verás el resultado en el mismo terminal:

<code>
PASS __tests__/index.android.js
PASS __tests__/index.ios.js
</code>

<code>
Test Suites: 2 passed, 2 total
Tests: 2 passed, 2 total
Snapshots: 0 total
Time: 1.085s
</code>

<code>
Ran all test suites.
</code>

<blockquote>Si ejecutas los test con el comando <code>npm run test -- --watch</code> el test runner se ejecutará en modo <em>escucha</em> y cada cambio que hagas en la base de tests y/o código (p.e. al guardar un fichero) hará que los tests se ejecuten de nuevo y de forma automática.

Puedes desarrollar de forma muy ágil dividiendo tu IDE/Escritorio en tres zonas:
<ul>
 	<li>Dos horizontales para editar los ficheros de tests y código</li>
 	<li>Una vertical con el terminal mostrando el resultado de los tests en tiempo real</li>
</ul>
</blockquote>
¡Todas las suites y tests se han ejecutado correctamente! (algo bastante lógico si tenemos en cuenta que aún no hemos tenido ocasión de <em>romper</em> nada). Pero antes de continuar, es necesario hacer una pequeña aclaración sobre ciertos aspectos a tener en cuenta cuando desarrollamos aplicaciones con React Native.

<h3 style="margin-top: 36px">Dos plataformas, dos bases de código, dos bases de tests</h3>
React Native permite desarrollar aplicaciones nativas tanto para iOS como para Android, y eso requiere mantener dos bases de código y otras tantas de tests (que pueden o no ser distintas, dependiendo de si nuestra aplicación hace uso de <em>features</em> exclusivas de uno u otro sistema operativo):

<code>
__tests__/index.android.js
__tests__/index.ios.js
index.android.js
index.ios.js
</code>

Los dos primeros ficheros son (como ya habrás adivinado) los tests correspondientes a ambas plataformas. Los dos últimos ficheros son los puntos de entrada a la aplicación correspondientes a cada una de ellas.

Por motivos obvios, tanto los tests como el código que descargues estarán replicados (salvo las referencias a una plataforma concreta). Cualquier nueva referencia a una plataforma concreta (p.e. sentencias <code style="color: black;background-color: #f5f5f5">import</code>) será relativa a la versión iOS (tenlo en cuenta si escribes o copias/pegas los tests y código conforme se muestran).

<blockquote>Modificar el/los fichero/s equivocado/s suele ser el origen de muchas situaciones en las que los tests arrojan resultados incoherentes</blockquote>

<h3 style="margin-top: 36px">Implementando el contador</h3>
<blockquote>Ejecuta <code>git checkout tags/0.1.0</code> para descargar la versión inicial</blockquote>

Las siguientes imágenes muestran las versiones inicial y final de la aplicación que queremos desarrollar:

<table style="margin: auto;margin-bottom: 36px" border="0">
  <tfoot align="center">
   <tr>
     <td>Versión inicial</td>
     <td>Versión final</td>
   </tr>
 </tfoot>
 <tbody>
   <tr>
     <td><img src="https://github.com/KairosDS/tdd-react-native/blob/master/docs/images/version_0-1-0.png?raw=true" /></td>
     <td><img src="https://github.com/KairosDS/tdd-react-native/blob/master/docs/images/version_1-0-0.png?raw=true" /></td>
   </tr>
 </tbody>
</table>

Puesto que TDD nos guía a desarrollar mediante un modelo iterativo e incremental, nuestro mejor candidato a primer y flamante test es uno que valide que el contador se muestra correctamente:
<pre><code style="font-size: 12px"><b>import React from 'react';
import SimpleCounter from '../index.ios.js';
import { shallow } from 'enzyme';
</b>import { expect } from 'chai';<b>

it('should display the counter', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#text-counter')).to.exist;
});
</b></code></pre>

Ejecutamos los tests con <code>npm test</code> (u observamos los resultados automáticamente si hemos ejecutado previamente <code>npm run test -- --watch</code>) y vemos que nuestro test falla:

<code>
Method “props” is only meant to be run on a single node. 0 found instead.
</code>

<code>
Tests: 1 failed, 1 passed, 2 total
</code>

<blockquote>Recuerda que al tener bases de test y código duplicadas, dependiendo de en cuantas de ellas trabajes de forma simultánea verás más o menos resultados <em>failed</em> y/o <em>passed</em> en el reporte de tests</blockquote>

El test nos está indicando que no puede encontrar ningún elemento con el selector <code style="color: black;background-color: #f5f5f5">#text-counter</code>, algo bastante lógico si tenemos en cuenta que aún no hemos implementado el código que hace pasar el test (¡tal como nos enseña TDD!), así que vamos a implementar el componente que hace pasar el test:

<pre><code style="font-size: 12px">export default class SimpleCounter extends Component {
  render() {
    return (
      &lt;View style={styles.container}&gt;
        <b>&lt;Text id="text-counter"&gt;&lt;/Text&gt;</b>
      &lt;/View&gt;
    );
  }
}</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Tests: 2 passed, 2 total
</code>

Puesto que nuestro contador debería de estar inicializado con valor <code style="color: black;background-color: #f5f5f5">0</code> por defecto, vamos a añadir un test que valide esta condición:

<pre><code style="font-size: 12px"><b>it('should display the counter set to zero', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#text-counter').props().children).to.equal('0');
});</b></code></pre>

<blockquote>Puedes acceder al contenido del componente <code style="color: black;background-color: #f5f5f5">&lt;Text&gt;</code>mediante su propiedad <code style="color: black;background-color: #f5f5f5">children</code>. Mas tarde veremos que, dependiendo de si dicho contenido es un literal o el resultado de una expresión, su tipo puede variar</blockquote>
Al ejecutarse el nuevo test vemos que falla:

<code>
AssertionError: expected undefined to equal '0'
</code>

<code>
Tests: 1 failed, 2 passed, 3 total
</code>

Así que vamos a implementar el código que hace pasar el test:
<pre><code style="font-size: 12px">&lt;Text id="text-counter"&gt;<b>0</b>&lt;/Text&gt;</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Tests: 3 passed, 3 total
</code>

¡Primera misión cumplida! Hemos implementado un contador que se comporta tal como esperamos y además está documentado y probado gracias a los tests que lo soportan (con todos los beneficios a largo plazo que esto nos va a proporcionar). Ahora es un buen momento para <em>comittear</em> los últimos cambios, añadir algunos estilos a nuestro componente y tal vez refactorizar nuestro código (teniendo la seguridad de que si <em>rompemos</em> algo, los tests nos avisarán).

<blockquote>El primer test que hemos implementado se ha vuelto redundante, ya que la condición que valida de forma explícita (que el contador existe) también se está validando en el segundo test de forma implícita. Aunque no es estrictamente necesario eliminarlo, se recomienda hacerlo para mantener la base de test lo más ligera posible (lo que nos va a hacer ganar unos milisegundos en cada ejecución que, en bases de tests con multitud de tests redundantes, pueden suponer un ahorro sustancial de tiempo).

Ten en cuenta que tiene sentido eliminar tests que son redundantes puesto que el porcentaje de cobertura de los tests no va a disminuir. Por contra, no es buena idea eliminar un test que valida una condición que, por simple o trivial que parezca, no es validada explicita ni implícitamente por otro test</blockquote>

<h3 style="margin-top: 36px">Implementando el botón de incremento</h3>
<blockquote>Ejecuta <code>git checkout tags/0.2.0</code> para descargar todo lo implementado hasta ahora</blockquote>

Ya hemos aplicado estilos a nuestro contador, eliminado tests redundantes, y todo sigue funcionando correctamente:

<code>
Tests: 2 passed, 2 total
</code>

Echemos la vista atrás y recordemos los requisitos de nuestra aplicación:

<ul>
  <li>Un contador (HECHO)</li>
  <li>Un botón que lo incrementará con cada pulsación (PENDIENTE)</li>
  <li>Un botón que lo reiniciará (PENDIENTE)</li>
</ul>

De los dos requisitos pendientes el más lógico de abordar en este momento es el botón de incremento (¿cómo podríamos probar un botón de reinicio del contador cuando nuestra aplicación ni siquiera es capaz de incrementarlo?), así que vamos a añadir un test que valide que el botón de incremento se muestra correctamente:
<pre><code style="font-size: 12px"><b>it('should display the Increment button', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#button-increment').props().title).to.equal('Increment');
});</b></code></pre>

Al ejecutarse el nuevo test vemos que falla:

<code>
Method “props” is only meant to be run on a single node. 0 found instead.
</code>

<code>
Tests: 1 failed, 2 passed, 3 total
</code>

Así que vamos a implementar el componente que hace pasar el test:
<pre><code style="font-size: 12px">&lt;View style={styles.container}&gt;
  &lt;Text id="text-counter" style={styles.counter}&gt;
    0
  &lt;/Text&gt;
  <b>&lt;Button id="button-increment"
            title="Increment"
  /&gt;</b>
&lt;/View&gt;</code></pre>

Y añadirlo a la claúsula <code style="color: black;background-color: #f5f5f5">import</code>:
<pre><code style="font-size: 12px">import {
  AppRegistry,
  StyleSheet,
  Text,
  <b>Button,</b>
  View
} from 'react-native';</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Warning: Failed prop type: The prop onPress is marked as required in Button, but its value is undefined.
</code>

<code>
Tests: 3 passed, 3 total
</code>

Si miras detenidamente el resultado, verás que se ha lanzado una advertencia; puedes ignorarla ya que vamos a eliminarla con el próximo test y el código que valida.

<blockquote>Cuando los test lanzan <em>warnings</em> o <em>errors</em> es muy importante interpretar con detenimiento el mensaje recibido, ya que el 90% de las veces es lo suficientemente autoexplicativo como para solucionar el error de forma tajante y sin caer en falsas presunciones (lo que puede ahorrarte mucho tiempo y dolores de cabeza)</blockquote>

Si refrescas el emulador, verás que ahora aparece un botón <em>Increment</em> debajo de nuestro contador, pero al pulsarlo no ocurre nada. Así que vamos a añadir un test que valide que el botón de incremento funciona correctamente:

<pre><code style="font-size: 12px"><b>it('should increment the counter when Increment button is pressed', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);
  wrapper.find('#button-increment').simulate('press');

  expect(wrapper.find('#text-counter').props().children).to.equal('1');
});</b></code></pre>

<blockquote>Tal vez te estés preguntando por qué en todos los test que hemos implementado hasta ahora algunas de sus sentencias se encuentran agrupadas mientras que otras están separadas por líneas en blanco. La razón es separar los tres bloques que pueden formar un test (<a href="http://wiki.c2.com/?ArrangeActAssert" target="_blank"><em>Arrange</em>, <em>Act</em> y <em>Assert</em></a>) de manera que nuestros tests sean más legibles y mantenibles.

Ten en cuenta que <em>Act</em> y/o <em>Arrange</em> pueden no ser necesarios, ya sea porque estamos implementando un test relativamente simple (y que muy probablemente se convertirá en un test redundante conforme ampliemos la base de tests) o porque se estén ejecutando en un <em>hook</em> al que tiene acceso nuestro test (p.e. <code style="color: black;background-color: #f5f5f5">beforeEach()</code>)
</blockquote> 

Al ejecutar el nuevo test vemos que falla, así que vamos a implementar el código que hace pasar el test:

<pre><code style="font-size: 12px">export default class SimpleCounter extends Component {
  <b>constructor() {
    super();

    this.state = {counter: 0};

    this.onPressButtonIncrement = this.onPressButtonIncrement.bind(this);
  }

  onPressButtonIncrement() {
    this.setState({counter: ++this.state.counter});
  }</b>

  render() {
    return (
      &lt;View style={styles.container}&gt;
        &lt;Text id="text-counter" style={styles.counter}&gt;
          <b>{this.state.counter}</b>
        &lt;/Text&gt;
        &lt;Button id="button-increment"
                title="Increment"
                <b>onPress={this.onPressButtonIncrement}</b>
        /&gt;
      &lt;/View&gt;
    );
  }
}</code></pre>

Ahora la advertencia ha desaparecido, pero nuestros test fallan de nuevo:

<code>
AssertionError: expected 0 to equal '0'
AssertionError: expected 1 to equal '1'
</code>

<code>
Tests: 2 failed, 2 passed, 4 total
</code>

Como dijimos previamente:
<blockquote>Puedes acceder al contenido del componente <code style="color: black;background-color: #f5f5f5">&lt;Button&gt;</code> mediante su propiedad <code style="color: black;background-color: #f5f5f5">children</code>. Mas tarde veremos que, dependiendo de si dicho contenido es un literal o el resultado de una expresión, su tipo puede variar</blockquote>
En otras palabras, ahora que el contenido del componente <code style="color: black;background-color: #f5f5f5">&lt;Text&gt;</code> ha cambiado de <code style="color: black;background-color: #f5f5f5">0</code> a <code style="color: black;background-color: #f5f5f5">{this.state.counter}</code>, el tipo devuelto es <em>integer</em> en lugar de <em>string</em>. Así que vamos a modificar los tests afectados para que validen contra un valor <em>integer</em>:

<pre><code style="font-size: 12px">it('should display the counter set as zero', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#text-counter').props().children).to.equal(<b>0</b>);
});

it('should increment the counter when Increment button is pressed', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);
  wrapper.find('#button-increment').simulate('press');

  expect(wrapper.find('#text-counter').props().children).to.equal(<b>1</b>);
});</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Tests: 4 passed, 4 total
</code>

¡Segunda misión cumplida! Hemos implementado un botón que incrementa el contador cada vez que lo pulsamos. Si refrescas el emulador e interactúas con la aplicación, verás que todo funciona correctamente. Ahora es un buen momento para <em>comittear</em> los últimos cambios, añadir algunos estilos a nuestro componente y tal vez refactorizar nuestro código (teniendo la seguridad, de nuevo, de que si <em>rompemos</em> algo, los tests nos avisarán).

<h3 style="margin-top: 36px">Implementando el botón de reinicio</h3>
<blockquote>Ejecuta <code>git checkout tags/0.3.0</code> para descargar todo lo implementado hasta ahora</blockquote>

Ya hemos aplicado estilos a nuestro botón de incremento, hemos añadido una segunda claúsula <code style="color: black;background-color: #f5f5f5">expect</code> en el test que implementamos en la sección anterior, y todo sigue funcionando correctamente:

<code>
Tests: 4 passed, 4 total
</code>

Echemos la vista atrás de nuevo y recordemos los requisitos de nuestra aplicación:
<ul>
  <li>Un contador (HECHO)</li>
  <li>Un botón que lo incrementará con cada pulsación (HECHO)</li>
  <li>Un botón que lo reiniciará (PENDIENTE)</li>
</ul>

Así que vamos a añadir los últimos tests. Comencemos con uno que valide que el botón de reinicio se muestra correctamente:

<pre><code style="font-size: 12px"><b>it('should display the Reset button', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#button-reset').props().title).to.equal('Reset');
});</b></code></pre>

Al ejecutarse el nuevo test vemos que falla:

<code>
Method “props” is only meant to be run on a single node. 0 found instead.
</code>

<code>
Tests: 1 failed, 4 passed, 5 total
</code>

Así que vamos a implementar el componente que hace pasar el test:
<pre><code style="font-size: 12px">&lt;View style={styles.container}&gt;
  &lt;Text id="text-counter" style={styles.counter}&gt;
    {this.state.counter}
  &lt;/Text&gt;
  &lt;Button id="button-increment"
          title="Increment"
          color="green"
          onPress={this.onPressButtonIncrement}
  /&gt;
  <b>&lt;Button id="button-reset"
          title="Reset"</b>
  /&gt;
&lt;/View&gt;</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Tests: 5 passed, 5 total
</code>

Tal como ocurría tras la primera implementación del botón de increment, al pulsar el botón de reinicio no ocurre nada. Así que vamos a añadir un test que valide que el botón de reinicio funciona correctamente:

<pre><code style="font-size: 12px"><b>it('should reset the counter when Reset button is pressed', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);
  wrapper.find('#button-increment').simulate('press');
  wrapper.find('#button-reset').simulate('press');

  expect(wrapper.find('#text-counter').props().children).to.equal(0);
});</b></code></pre>

Al ejecutar el nuevo test vemos que falla:

<code>
AssertionError: expected 1 to equal 0
</code>

Así que vamos a implementar el código que hace pasar el test:

<pre><code style="font-size: 12px">export default class SimpleCounter extends Component {
  constructor() {
    super();

    this.state = {counter: 0};

    this.onPressButtonIncrement = this.onPressButtonIncrement.bind(this);
    <b>this.onPressButonReset = this.onPressButonReset.bind(this);</b>
  }

  onPressButtonIncrement() {
    this.setState({counter: ++this.state.counter});
  }

  <b>onPressButonReset() {
    this.setState({counter: 0});
  }</b>

  render() {
    return (
      &lt;View style={styles.container}&gt;
        &lt;Text id="text-counter" style={styles.counter}&gt;
          {this.state.counter}
        &lt;/Text&gt;
        &lt;Button id="button-increment"
                title="Increment"
                color="green"
                onPress={this.onPressButtonIncrement}
        /&gt;
        &lt;Button id="button-reset"
                title="Reset"
                <b>onPress={this.onPressButonReset}</b>
        /&gt;
      &lt;/View&gt;
    );
  }
}</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Tests: 3 passed, 3 total
</code>


¡Tercera y última misión cumplida! Hemos implementado un botón que reinicia el contador cada vez que lo pulsamos. Si refrescas el emulador e interactúas con la aplicación, verás que todo funciona correctamente. Sin embargo, no nos vamos a detener aquí, y vamos a hacer nuestra aplicación un poco más atractiva aplicando un color al botón de reinicio. Así que vamos a modificar el primer test que hemos implementado en esta sección para que valide una nueva condición:

<blockquote>Este mismo paso se efectuó en el botón de incremento en las tareas de refactor de la sección anterior (como estoy seguro que habrás notado). Y puesto que entonces lo omitimos del tutorial, ahora es buen momento para darle la oportunidad de <em>revelarse</em></blockquote>

<pre><code style="font-size: 12px">it('should display the Reset button', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#button-reset').props().title).to.equal('Reset');
  <b>expect(wrapper.find('#button-increment').props().color).to.equal('green');</b>
});</code></pre>

Al ejecutar la nueva condición vemos que el test pasa (¡pero debería haber fallado!). El problema es que hemos introducido dos <em>typo's</em> (¿tal vez haciendo <em>copy/paste</em>...?)

<ul>
  <li><code style="color: black;background-color: #f5f5f5">find('#button-increment')</code> en lugar de <code style="color: black;background-color: #f5f5f5">find('#button-reset')</code></li>
  <li><code style="color: black;background-color: #f5f5f5">equal('green')</code> en lugar de <code style="color: black;background-color: #f5f5f5">equal('red')</code></li>
</ul>

Así que vamos a corregirlo:

<blockquote>Si quieres ser un desarrollador feliz, evita hacer <em>copy/paste</em></blockquote>

<pre><code style="font-size: 12px">it('should display the Reset button', () =&gt; {
  const wrapper = shallow(&lt;SimpleCounter/&gt;);

  expect(wrapper.find('#button-reset').props().title).to.equal('Reset');
  <b>expect(wrapper.find('<b>#button-reset</b>').props().color).to.equal('red');</b>
});</code></pre>

Ahora sí, al ejecutar la nueva condición corregida vemos que el test falla:

<code>
AssertionError: expected undefined to equal 'red'
</code>

<code>
Tests: 1 failed, 5 passed, 6 total
</code>

<blockquote>Al implementar un nuevo test o añadir validaciones a un test existente, <strong>es muy importante ver que el test falla</strong>. Si el test pasa es que:
<ul>
 	<li>Estamos validando una condición previamente validada (test redundante)</li>
 	<li>Tenemos un falso positivo (test incorrecto)</li>
</ul>
No olvides nunca el ciclo de desarrollo con TDD: ROJO -&gt; VERDE -&gt; REFACTOR</blockquote>
Así que vamos a implementar el código que hace pasar el test:

<pre><code style="font-size: 12px">&lt;Button id="button-reset"
      title="Reset"
      <b>color="red"</b>
      onPress={this.onPressButonReset}
/&gt;</code></pre>

Ahora todos nuestros tests pasan de nuevo:

<code>
Tests: 6 passed, 6 total
</code>

¡Ahora nuestra aplicación está casi lista para marcarla <em>ready for production</em>!

<h3 style="margin-top: 36px">Refactorizando</h3>
<blockquote>Ejecuta <code style="color: black;background-color: #f5f5f5">git checkout tags/0.4.0</code> para descargar todo lo implementado hasta ahora</blockquote>
Ya hemos hablado en un par de ocasiones del ciclo de TDD (ROJO -&gt; VERDE -&gt; REFACTOR). Normalmente el último paso, refactor, puede omitirse (o mejor dicho post-ponerse) hasta que nos sintamos cómodos con todos los nuevos tests y código que hemos implementado. Puesto que nuestra flamante aplicación está terminada, y no hemos realizado esta tarea en ningún momento, ahora sí que es necesario abordarla para que las bases de código y test queden lo más legibles y mantenibles posible.

<blockquote>Aquellos que empiezan a usar la metodología TDD suelen tener la falsa impresión de que solo es necesario refactorizar la base de código. Sin embargo, es igual de importante (siempre que sea necesario) refactorizar también la base de tests</blockquote>

Comencemos echando un vistazo a la base de código, y a algunos <em>magic numbers</em> que aparecen en ella:
<pre><code style="font-size: 12px">constructor() {
  super();

  this.state = {counter: 0}; // magic number!

  this.onPressButtonIncrement = this.onPressButtonIncrement.bind(this);
  this.onPressButonReset = this.onPressButonReset.bind(this);
}

onPressButtonIncrement() {
  this.setState({counter: ++this.state.counter});
}

onPressButonReset() {
  this.setState({counter: 0}); // magic number!
}</code></pre>

Así que vamos a modificar el código para sustituir los <em>magic numbers</em> por una constante con <a href="http://www.davidmarco.es/articulo/usando-buenos-nombres" target="_blank">un nombre descriptivo</a>:

<pre><code style="font-size: 12px">import React, {Component} from 'react';
import {
  AppRegistry,
  StyleSheet,
  Text,
  Button,
  View
} from 'react-native';

<b>const ZERO_COUNT = 0;</b>

export default class SimpleCounter extends Component {
  constructor() {
    super();

    this.state = {counter: <b>ZERO_COUNT</b>};

    this.onPressButtonIncrement = this.onPressButtonIncrement.bind(this);
    this.onPressButonReset = this.onPressButonReset.bind(this);
  }

  onPressButtonIncrement() {
    this.setState({counter: ++this.state.counter});
  }

  onPressButonReset() {
    this.setState({counter: <b>ZERO_COUNT</b>});
  }

  render() {
    return (
      &lt;View style={styles.container}&gt;
        &lt;Text id="text-counter" style={styles.counter}&gt;
          {this.state.counter}
        &lt;/Text&gt;
        &lt;Button id="button-increment"
                title="Increment"
                color="green"
                onPress={this.onPressButtonIncrement}
        /&gt;
        &lt;Button id="button-reset"
                title="Reset"
                color="red"
                onPress={this.onPressButonReset}
        /&gt;
      &lt;/View&gt;
    );
  }
}</code></pre>

Al ejecutar los tests vemos que siguen pasando.

<blockquote>La red de seguridad que ofrece una amplia cobertura de tests en tiempo real no tiene precio. Tener la certeza de que un cambio en nuestra base de código no rompe nada es algo que, dadas la dificultad y la exigencia de nuestro negocio, no puede pagarse</blockquote>

Ahora que nuestra base de código es más legible (y no parece ser necesario ningún refactor adicional) continuemos echando un vistazo a la base de tests. Lo primero que llama la atención es la sentencia <code style="color: black;background-color: #f5f5f5">const wrapper = shallow(&lt;SimpleCounter/&gt;);</code> duplicada en todos los tests. Así que vamos a implementar un <em>hook</em> <code style="color: black;background-color: #f5f5f5">beforeEach</code> donde declarar dicha sentencia (y que el <em>test runner</em> ejecutará de forma automática antes de cada test) y a eliminar todas las sentencias duplicadas:

<pre><code style="font-size: 12px">import React from 'react';
import SimpleCounter from '../index.ios.js';
import { shallow } from 'enzyme';
import { expect } from 'chai';

<b>let wrapper;

beforeEach(() =&gt; {
  wrapper = shallow(&lt;SimpleCounter/&gt;);
});</b>

it('should display the counter set as zero', () =&gt; {
  expect(wrapper.find('#text-counter').props().children).to.equal(0);
});

it('should display the Increment button', () =&gt; {
  expect(wrapper.find('#button-increment').props().title).to.equal('Increment');
  expect(wrapper.find('#button-increment').props().color).to.equal('green');
});

it('should increment the counter when Increment button is pressed', () =&gt; {
  wrapper.find('#button-increment').simulate('press');

  expect(wrapper.find('#text-counter').props().children).to.equal(1);
});

it('should display the Reset button', () =&gt; {
  expect(wrapper.find('#button-reset').props().title).to.equal('Reset');
  expect(wrapper.find('#button-reset').props().color).to.equal('red');
});

it('should reset the counter when Reset button is pressed', () =&gt; {
  wrapper.find('#button-increment').simulate('press');
  wrapper.find('#button-reset').simulate('press');

  expect(wrapper.find('#text-counter').props().children).to.equal(0);
});</code></pre>

Lo segundo que llama la atención es que todos los tests están a un mismo nivel, aunque unos de ellos describen el contexto inicial de nuestra aplicación mientras que otros describen las interacciones del usuario. Así que vamos a organizarlos mediante claúsulas <code style="color: black;background-color: #f5f5f5">describe</code> para documentar dichos contextos:

<pre><code style="font-size: 12px">import React from 'react';
import SimpleCounter from '../index.ios.js';
import { shallow } from 'enzyme';
import { expect } from 'chai';

<b>describe('&lt;SimpleCounter&gt;', () =&gt; {</b>
let wrapper;

beforeEach(() =&gt; {
  wrapper = shallow(&lt;SimpleCounter/&gt;);
});

<b>describe('initial state', () =&gt; {</b>
  it('should display the counter set as zero', () =&gt; {
    expect(wrapper.find('#text-counter').props().children).to.equal(0);
  });

  it('should display the Increment button', () =&gt; {
    expect(wrapper.find('#button-increment').props().title).to.equal('Increment');
    expect(wrapper.find('#button-increment').props().color).to.equal('green');
  });

  it('should display the Reset button', () =&gt; {
    expect(wrapper.find('#button-reset').props().title).to.equal('Reset');
    expect(wrapper.find('#button-reset').props().color).to.equal('red');
  });
<b>});</b>

  <b>describe('user interactions', () =&gt; {</b>
    it('should increment the counter when Increment button is pressed', () =&gt; {
      wrapper.find('#button-increment').simulate('press');

      expect(wrapper.find('#text-counter').props().children).to.equal(1);
    });

    it('should reset the counter when Reset button is pressed', () =&gt; {
      wrapper.find('#button-increment').simulate('press');
      wrapper.find('#button-reset').simulate('press'

      expect(wrapper.find('#text-counter').props().children).to.equal(0);
    });
  <b>});</b>
<b>});</b></code></pre>

<blockquote>De cara a la organizar todos los tests que implementemos, es una buena idea nombrarlos usando semántica que describa el contexto en el que se ejecutan (p.e. <code style="color: black;background-color: #f5f5f5">it('should &lt;DO SOMETHING&gt; when &lt;SOME CONTEXT&gt;', () =&gt; { ... });</code>). Esto nos ayudará en las futuras tareas de refactor a organizarlo de forma adecuada (incluso si nunca llegamos a organizarlo, estaremos indicado a los usuarios de nuestro componente información muy valiosa de cara a usarlo y mantenerlo). En nuestro caso concreto, un ejemplo podría ser la necesidad de añadir un test que validara que el botón de incremento realice una tarea adicional que requiriera su propio test:

<pre><code style="font-size: 12px"><b>it('should record the current time and date when Increment button is pressed', () =&gt; { ... });</b></code></pre>

Ahora tendríamos dos tests haciendo referencia al mismo contexto y podríamos agruparlos juntos:

<pre><code style="font-size: 12px">describe('user interactions', () =&gt; {
  <b>describe('when increment button is pressed' ()=&gt; {</b>
    it('should increment the counter', () =&gt; { ... });
    it('should record the current time and date', () =&gt; { ... });
  <b>});</b>
});</code></pre>
</blockquote>

<h3 style="margin-top: 36px">Resumen</h3>
<blockquote>Ejecuta <code>git checkout master</code> para descargar la versión final</blockquote>
React Native nos ayuda a crear componentes encapsulados y reutilizables. TDD nos invita a desarrollar software encapsulado y reutilizable. <em>Love is in the air</em>!

En este tutorial hemos visto lo fácil y efectivo que resulta crear mediante TDD una aplicación sencilla pero robusta, con una cobertura de tests total y que es mantenible y escalable. Una aplicación que compila a código nativo iOS/Android usando una base de código común y que puedes refrescar <em>en caliente</em> para ver los últimos cambios.

Adiós trabajar con múltiples lenguajes de desarrollo (Swift/Objective-C/Java).

Adiós empaquetar cada cambio, desplegar en un emulador o dispositivo real y probar <em>a mano</em>.

Adiós introducir nuevos bugs o código que no se comporta como esperas.

&nbsp;

<strong>Hola React Native + TDD.</strong>