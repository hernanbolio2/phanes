<p align="center">
  <img src="docs/assets/logotipo-oscuro.png" width="560" alt="PHANES Medical Image Viewer">
</p>

<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<p align="center"><b>Visor de imágenes médicas DICOM nativo para macOS</b><br>Pensado para las necesidades reales de la práctica clínica. Gratuito para uso personal, educativo y de investigación.</p>

<p align="center">
  <a href="https://github.com/hernanbolio2/phanes/releases/download/v1.0-beta1/Phanes_1.0_Beta1.dmg"><img alt="Descargar Phanes 1.0 Beta 1" src="https://img.shields.io/badge/Descargar-1.0%20Beta%201-1F64D1?style=for-the-badge&logo=apple&logoColor=white"></a>
  <img alt="macOS 26 o posterior" src="https://img.shields.io/badge/macOS-26%2B-10305F?style=for-the-badge">
  <img alt="Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-arm64-10305F?style=for-the-badge">
</p>

<p align="center">
  <a href="https://hernanbolio2.github.io/phanes/">Sitio web</a> ·
  <a href="https://github.com/hernanbolio2/phanes/releases">Versiones</a> ·
  <a href="https://github.com/hernanbolio2/phanes/issues/new/choose">Reportar un problema</a> ·
  <a href="https://ko-fi.com/phanesproject">Apoyar en Ko-fi</a>
</p>

> [!WARNING]
> **No validado para diagnóstico.** Phanes es un visor de imágenes DICOM para educación, investigación y revisión no diagnóstica. No es un dispositivo médico, no cuenta con registro sanitario (COFEPRIS, FDA, CE) y no está validado para diagnóstico ni para decisiones clínicas. Las mediciones, reconstrucciones 3D/MPR y estadísticas son aproximadas y deben verificarse con un sistema validado.

<p align="center">
  <img src="docs/assets/shots/torax-1x2-2000.webp" width="900" alt="Phanes">
  <br><sub>Captura con estudios públicos anonimizados de The Cancer Imaging Archive (TCIA): no contiene datos de pacientes reales.</sub>
</p>

## Qué es

**PHANES Medical Image Viewer** es una app nativa para Mac con Apple Silicon para abrir, organizar, ver, medir, reconstruir y exportar estudios DICOM (TC, RM, radiografía…).

Horos cerró: su sitio oficial ya no está disponible, la app dejó de distribuirse y su última versión da problemas en las versiones recientes de macOS. Phanes nació como su **mejora y reinterpretación**, nativa y compatible: se siente familiar si vienes de Horos, abre tus bibliotecas de Horos sin modificarlas y migra sus imágenes, con una interfaz propia, oscura y moderna. Todo se procesa en tu Mac y viene autocontenida: no hay que instalar nada aparte.

*Phanes*, en la mitología griega, es el dios primordial de la luz: «el que saca a la luz».

## Funciones

| | |
|---|---|
| **Biblioteca portátil** | Una carpeta en tu Mac o en un disco externo. Los estudios se ordenan solos por paciente y estudio, y la biblioteca se abre aunque la cambies de disco. |
| **Importar** | Archivos, carpetas o ZIP; arrastrando desde Finder o al conectar un disco o memoria USB con DICOM. |
| **Compatible con Horos** | Abre bibliotecas de Horos en solo lectura, sin modificarlas, y migra sus imágenes a una biblioteca de Phanes. |
| **Visor 2D** | 1×1, 1×2, 1×3 y 2×2; cortes sincronizados, líneas de referencia, letras de orientación, valor HU bajo el cursor, cine de 2 a 30 fps y desplazamiento fluido en series de cientos de cortes. |
| **Ventana / nivel** | Presets en las teclas 1–9 (cerebro, subdural, ictus, pulmón, mediastino, abdomen, hígado, hueso, hueso temporal), 0 para la ventana original y presets propios. Girar, voltear e invertir grises. |
| **Mediciones** | Distancia, línea múltiple, ángulo, rectángulo, elipse, mano alzada, polígono y punto; estadísticas de ROI con histograma; perfil de densidades, Cobb, ABC/2, desviación de línea media, índice de Evans, índice cardiotorácico, región por umbral y volúmenes por contornos. |
| **3D** | MPR con planos oblicuos y Thick Slab (MIP, MinIP, promedio); Volume Rendering en GPU con 19 presets, recorte y tijeras 3D; MIP. |
| **Exportar** | Corte como PNG, serie como video o imágenes «exactamente como se ve»; serie o estudio como DICOM. Arrastra pacientes a Finder para copiarlos. |
| **Idiomas** | Español e inglés, según el idioma de macOS. |
| **Apariencia** | Tema claro u oscuro, según la configuración de macOS o a elección en Visor › Apariencia. |

**Formatos:** JPEG baseline, extended y lossless, JPEG-LS, RLE y JPEG 2000 en escala de grises (MONOCHROME1/2 de 8 o 16 bits) y RGB de 8 bits sin comprimir. Aún no admite color comprimido, YBR, paletas DICOM ni archivos deflated.

## Instalación

**Requisitos:** macOS 26 (Tahoe) o posterior y Mac con Apple Silicon (M1 o posterior). No es compatible con Mac Intel.

1. Descarga `Phanes_1.0_Beta1.dmg` desde [Versiones](https://github.com/hernanbolio2/phanes/releases/tag/v1.0-beta1).
2. Ábrelo y arrastra **Phanes** a **Aplicaciones**.
3. **Autorízala la primera vez desde Ajustes:** Phanes aún no tiene firma de Apple, así que macOS la bloquea la primera vez que la abres. Cierra el aviso sin moverla a la papelera, ve a **Ajustes del Sistema › Privacidad y seguridad**, baja hasta «Seguridad» y pulsa **«Abrir igualmente»** junto al aviso de Phanes; confirma con tu contraseña o Touch ID. Solo se hace una vez.

Para comprobar la descarga, compara su SHA-256 con el publicado en la versión:

```sh
shasum -a 256 ~/Downloads/Phanes_1.0_Beta1.dmg
```

## Privacidad

Las imágenes se procesan localmente en tu Mac. Phanes no envía datos de pacientes a Internet. Quien use la app es responsable de proteger la información de salud según la normativa aplicable (en México, la LFPDPPP y la NOM-024-SSA3-2012).

## Reportar un problema

Usa [Issues](https://github.com/hernanbolio2/phanes/issues/new/choose). Si la app se trabó, adjunta `~/Library/Logs/Phanes/respuesta.log`: no contiene datos de pacientes.

> [!CAUTION]
> **Nunca subas estudios, capturas ni nombres de pacientes reales.** Describe el problema con palabras o usa imágenes anonimizadas.

## Apoya el proyecto

Phanes es un proyecto gratuito e independiente, hecho con la práctica clínica en mente. Si te sirve para estudiar, enseñar o investigar, puedes apoyarlo en **[Ko-fi](https://ko-fi.com/phanesproject)**. Los donativos ayudan a cubrir el tiempo de desarrollo y, más adelante, la firma de Apple para que la app abra sin avisos.

## Contacto

Contacto (dudas, comentarios, pruebas y permisos de uso clínico, comercial o institucional): **[phanesmedical@gmail.com](mailto:phanesmedical@gmail.com)**. Para errores y sugerencias, usa [Issues](https://github.com/hernanbolio2/phanes/issues/new/choose). No envíes datos de pacientes por correo.

## Licencia

Phanes es software propietario de uso gratuito para fines **personales, educativos y de investigación**, según la [Licencia de uso de Phanes](LICENSE) (rige el texto en español; [traducción de referencia en inglés](LICENSE.en.txt)). Puedes compartir el instalador oficial sin modificarlo, sin cobrar por él y con la licencia incluida. El uso clínico, comercial o institucional requiere autorización por escrito. El código fuente no es público.

Phanes incluye componentes de terceros bajo sus propias licencias de código abierto (DCMTK, OpenJPEG, GDCM, CharLS, libjpeg-turbo y otros); el texto íntegro de cada una está dentro de la app, en «Acerca de Phanes».

<sub>DICOM® es una marca registrada de la National Electrical Manufacturers Association (NEMA). Horos™ y OsiriX® son marcas de sus respectivos titulares; Phanes es un proyecto independiente, no deriva de su código y no está afiliado, patrocinado ni respaldado por ellos. Apple, Mac y macOS son marcas de Apple Inc.</sub>

<p align="center"><sub>© 2026 Hernán Bolio · Phanes Medical Image Viewer</sub></p>
