# Libellum Remote — dependencias de origen git

Este repositorio **no contiene código propio**. Es una copia literal del código de las dependencias
de [Libellum Remote](https://github.com/jhonanderson52/libellum-remote) que no vienen de
[crates.io](https://crates.io) sino de repositorios git de terceros, en los commits exactos con los
que se construyeron los binarios entregados.

## Por qué existe

Dos motivos, y son distintos.

**1. La AGPL-3.0.** El código fuente correspondiente de un programa incluye las librerías necesarias
para construirlo y ejecutarlo, no solo el código propio. Si una de estas dependencias desapareciera
de su repositorio de origen, no podríamos entregar el código correspondiente de binarios que ya
hemos distribuido, y esa obligación es nuestra, no de quien mantiene la librería.

**2. Poder reconstruir.** Estas dependencias están fijadas por commit **únicamente en
`Cargo.lock`**: el `Cargo.toml` del proyecto no lleva `rev =`, así que lo que manda es la rama. Un
*force-push* en el repositorio de origen dejaría al `lock` sin poder resolver, y con él se perdería
la capacidad de reconstruir un binario ya entregado.

Las otras 518 dependencias del binario vienen de crates.io y **no se archivan aquí**: crates.io no
borra versiones publicadas, ni siquiera cuando se retiran, así que siguen siendo descargables.

## Qué contiene exactamente

44 paquetes de 24 repositorios de `rustdesk-org`, **32.5 MB**.

Solo el código que de verdad se compila, no los repositorios enteros. La diferencia importa: el
*checkout* completo de `wezterm` ocupa 737 MB y de él se usan dos crates. Los 24 repositorios
enteros suman 882 MB; lo que aquí se guarda son 32 MB.

Se excluyen `.git`, `target` y `.github` de cada paquete.

## Inventario

| Repositorio de origen | Paquete | Licencia declarada | Commit |
|---|---|---|---|
| `The-Fat-Controller` | `tfc` 0.7.0 | MIT OR Apache-2.0 | 78bb80a8e |
| `arboard` | `arboard` 3.4.0 | MIT OR Apache-2.0 | c7d5781f5 |
| `clipboard-master` | `clipboard-master` 4.0.0-beta.6 | MIT | 522fafb65 |
| `confy` | `confy` 0.4.0-2 | MIT/X11 OR Apache-2.0 | 83db9ec19 |
| `cpal` | `cpal` 0.15.3 | Apache-2.0 | 3361bd6aa |
| `default_net` | `default_net` 0.1.0 | (sin declarar) | 78f8f70cd |
| `impersonate-system` | `impersonate_system` 0.1.0 | (sin declarar) | 2f429010a |
| `kcp-sys` | `kcp-sys` 0.1.0 | MIT | 938eda3e5 |
| `machine-uid` | `machine-uid` 0.3.0 | MIT | 381ff579c |
| `magnum-opus` | `magnum-opus` 0.4.0 | MIT/Apache-2.0 | 588c6e1f9 |
| `netdev` | `default-net` 0.22.0 | MIT | cda9ab9d6 |
| `nokhwa` | `nokhwa` 0.10.7 | Apache-2.0 | f149b074d |
|  | `nokhwa-bindings-linux` 0.1.1 | Apache-2.0 |  |
|  | `nokhwa-bindings-macos` 0.2.2 | Apache-2.0 |  |
|  | `nokhwa-bindings-windows` 0.4.2 | Apache-2.0 |  |
|  | `nokhwa-core` 0.1.5 | Apache-2.0 |  |
| `parity-tokio-ipc` | `parity-tokio-ipc` 0.7.3-6 | MIT/Apache-2.0 | d0ae39bff |
| `rdev` | `rdev` 0.5.0-2 | MIT | bfb285414 |
| `rust-sciter` | `sciter-rs` 0.5.57 | MIT | 5322f3a75 |
| `rust-webm` | `webm` 1.1.0 | MPL-2.0 | d2c4d3ac1 |
|  | `webm-sys` 1.0.4 | MPL-2.0 |  |
| `sysinfo` | `sysinfo` 0.29.10 | MIT | 90b1705d9 |
| `tao` | `tao` 0.25.0 | Apache-2.0 | 74684bd8b |
| `tokio-socks` | `tokio-socks` 0.5.2-3 | MIT | bdb9aa3de |
| `tokio-tungstenite` | `tokio-tungstenite` 0.29.0 | MIT | c241b11b0 |
| `tungstenite-rs` | `tungstenite` 0.29.0 | MIT OR Apache-2.0 | efce47e53 |
| `wallpaper.rs` | `wallpaper` 3.2.0 | Unlicense | ce4a0cd3f |
| `webrtc` | `interceptor` 0.14.0 | MIT OR Apache-2.0 | 49c89bd8d |
|  | `rtcp` 0.13.0 | MIT OR Apache-2.0 |  |
|  | `rtp` 0.13.0 | MIT OR Apache-2.0 |  |
|  | `sdp` 0.8.0 | MIT OR Apache-2.0 |  |
|  | `stun` 0.8.0 | MIT OR Apache-2.0 |  |
|  | `turn` 0.10.0 | MIT OR Apache-2.0 |  |
|  | `webrtc` 0.13.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-data` 0.11.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-dtls` 0.12.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-ice` 0.13.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-mdns` 0.9.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-media` 0.10.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-sctp` 0.12.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-srtp` 0.15.0 | MIT OR Apache-2.0 |  |
|  | `webrtc-util` 0.11.0 | MIT OR Apache-2.0 |  |
| `wezterm` | `filedescriptor` 0.8.2 | MIT | a181db18c |
|  | `portable-pty` 0.8.1 | MIT |  |

### Paquetes sin licencia declarada

- `default_net`
- `impersonate_system`

No se les añade un fichero de licencia: poner una licencia en nombre de un tercero no nos
corresponde. La interpretación adoptada —que se distribuyen bajo AGPL-3.0, los términos del
conjunto— está razonada en
[`docs/adr/0007`](https://github.com/jhonanderson52/libellum-remote/blob/main/docs/adr/0007-dependencias-de-rustdesk-org-sin-licencia-declarada.md)
del repositorio principal.

## Qué NO contiene

- **Dependencias de otras plataformas.** Siete paquetes de `rustdesk-org` no entran en el binario de
  Windows y por eso no están: `android-wakelock`, `evdev`, `fuser`, `keepawake`, `rust-pulsectl`,
  `tao-macros` (solo Android) y `hwcodec`. Este último sí entra en las compilaciones de la CI, y
  tiene espejo propio en
  [`libellum-hwcodec`](https://github.com/jhonanderson52/libellum-hwcodec) junto a su submódulo en
  [`libellum-externals`](https://github.com/jhonanderson52/libellum-externals).
- **El historial de git** de cada fork. El código fuente correspondiente es el código, no su
  historia. Quien necesite el historial lo tiene en los repositorios de origen mientras existan, y
  los espejos completos de las dependencias sin licencia declarada están en
  [`libellum-default-net`](https://github.com/jhonanderson52/libellum-default-net),
  [`libellum-impersonate-system`](https://github.com/jhonanderson52/libellum-impersonate-system),
  [`libellum-hwcodec`](https://github.com/jhonanderson52/libellum-hwcodec) y
  [`libellum-hbb-common`](https://github.com/jhonanderson52/libellum-hbb-common).
- **Modificación alguna.** Es copia literal. Si algún paquete se modificara, dejaría de ser un
  archivo y tendría que decirlo aquí.

## Verificación

Comprobado clonando este repositorio y comparando **byte a byte** cada fichero contra la caché de
cargo del equipo que construyó los binarios:

| | |
|---|---|
| Ficheros idénticos | **4499** |
| Ficheros ausentes | **0** |
| Ficheros distintos | 7 |

Los 7 que difieren son el propio `.gitattributes` de `tao` y seis fragmentos de changelog de
`tao/tao/.changes/`. **Ninguno es código ni fichero de licencia.** La causa está identificada: el
`.gitattributes` de `tao` contiene `* text=auto`, y en git las reglas del directorio más cercano
ganan a las de la raíz, así que para esa ruta anula el `* -text` de este repositorio y git normaliza
los finales de línea. Se deja así a propósito: quitar o alterar ese fichero haría que la copia
dejara de ser literal, que es peor que una diferencia de saltos de línea en un changelog.

Todos los `.rs`, `.c`, `.h`, `.toml` y ficheros de licencia son idénticos.

## Cómo se regeneró

Con `scripts/reunir-dependencias-git.py` del repositorio principal, que lee los commits de
`Cargo.lock` y las rutas de `docs/evidencia/F5/SBOM-rust-windows-x64.json`. Las rutas se toman del
SBOM y no se adivinan por el nombre de la carpeta: adivinarlas falla con los crates que viven
*dentro* de otro repositorio (`nokhwa-bindings-windows`, `interceptor`, `rtcp`) y con los que cargo
renombra añadiendo un hash.

`INVENTARIO.json` lleva el detalle en forma legible por máquina.

## Cómo usarlo si hiciera falta

Si un repositorio de origen desapareciera, en el `Cargo.toml` correspondiente se sustituye la URL
por la ruta local a la copia de este repositorio:

```toml
# antes
dependencia = { git = "https://github.com/rustdesk-org/dependencia" }
# despues
dependencia = { path = "../libellum-dependencias/dependencia/dependencia" }
```

Y se regenera el `Cargo.lock`. Mientras los originales sigan en pie no hace falta tocar nada.
