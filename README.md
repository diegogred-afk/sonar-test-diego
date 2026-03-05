# sonar-test-diego

Este es un proyecto de prueba para SonarCloud y n8n.

## Código de ejemplo (para que Sonar lo analice)

function helloWorld() {
  console.log("Hello World!");
  // Esta línea es un bug intencional para fallar Quality Gate
  console.log(undefinedVariable); // ← ERROR aquí
}

helloWorld();
