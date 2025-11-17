Curso de Rust


### 🔹 #1  🗓️ 17-11-2025

- Instalación en Ubuntu
           - Creo desde la Carpeta personal, un directorio, llamado "Rust"
           - Me muevo a ella
           - abro la shell, y ejecuto:
                  `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`



```diff
+ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                                                     QWEN - 1
+ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

```
Acabo de instalar Rust en mi Ubuntu. Me sale esto:
Rust is installed now. Great!

To get started you may need to restart your current shell.
This would reload your PATH environment variable to include
Cargo's bin directory ($HOME/.cargo/bin).

To configure your current shell, you need to source
the corresponding env file under $HOME/.cargo.

This is usually done by running one of the following (note the leading DOT):
. "$HOME/.cargo/env"            # For sh/bash/zsh/ash/dash/pdksh
source "$HOME/.cargo/env.fish"  # For fish
source $"($nu.home-path)/.cargo/env.nu"  # For nushell


Debo hacer algo más?
```

Sí, es recomendable que ejecutes uno de los comandos para cargar las variables de entorno en tu shell actual, de lo contrario no podrás usar `cargo` o `rustc` hasta que abras una nueva terminal.

Como usas **Ubuntu 24.04.3 LTS**, es muy probable que estés usando **bash** como shell predeterminado. Por lo tanto, ejecuta este comando:

```bash
. "$HOME/.cargo/env"
```

**Importante:** Fíjate en el punto (.) al inicio — es parte del comando. No lo omitas.

Una vez que lo ejecutes, podrás verificar que Rust está correctamente configurado con:

```bash
rustc --version
cargo --version
```

Si ves las versiones instaladas, ¡todo está listo!

### ¿Y para siempre?
Si quieres que esto se aplique automáticamente en todas las nuevas terminales (sin tener que ejecutarlo cada vez), agrega esa línea a tu archivo de configuración de shell, por ejemplo:

```bash
echo '. "$HOME/.cargo/env"' >> ~/.bashrc
```

Luego, recarga tu configuración:

```bash
source ~/.bashrc
```

Y ya estarás listo para desarrollar con Rust sin preocuparte por la configuración en el futuro. 🚀


```diff
+ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                                                     QWEN - FIN -1
+ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

```

- Abro Visual Studio Code, selecciono extensiones, e instalo:
  - `rust-analyzer`

- Luego en Visual Studio Code, voy a documentos, y visualizo un terminal
- Dentro de la terminal, escribo:
  - rustc --version
    (debe salir algo)
  - cargo new hola_rust
    (crea el primer proyecto, llamado "hola_rust"
  - cd hola_rust
    (cambio al directorio del proyecto)
  - cargo run
    (ejecuto el proyecto)
    (debe aparecer: "Hello World!"

