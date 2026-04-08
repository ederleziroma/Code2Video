# Code2Video: Generación de Video mediante Código

<p align="right">
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">简体中文</a> | <b>Español</b>
</p>

<p align="center">
  <b>Code2Video: Un Paradigma Centrado en Código para la Generación de Videos Educativos</b>
</p>
<video src="assets/video.mp4" width="600" controls>
  Tu navegador no soporta la etiqueta de video.
</video>

<p align="center">
  <a href="https://scholar.google.com.hk/citations?user=9lIMS-EAAAAJ&hl=zh-CN&oi=sra">Yanzhe Chen*</a>,
  <a href="https://qhlin.me/">Kevin Qinghong Lin*</a>,
  <a href="https://scholar.google.com/citations?user=h1-3lSoAAAAJ&hl=en">Mike Zheng Shou</a> <br>
  Show Lab @ National University of Singapore
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2510.01174">📄 Artículo</a> &nbsp; | &nbsp;
  <a href="https://huggingface.co/papers/2510.01174">🤗 Daily Paper</a> &nbsp; | &nbsp;
  <a href="https://huggingface.co/datasets/YanzheChen/MMMC">🤗 Dataset</a> &nbsp; | &nbsp;
  <a href="https://showlab.github.io/Code2Video/">🌐 Sitio Web del Proyecto</a> &nbsp; | &nbsp;
  <a href="https://x.com/KevinQHLin/status/1974199353695941114">💬 X (Twitter)</a>
</p>

https://github.com/user-attachments/assets/d906423f-734a-41c9-b102-b113ad3b3c25

<p align="center">
<table style="width: 90%; border-collapse: collapse; text-align: center; margin: auto;">
  <thead>
    <tr>
      <th style="text-align: center; padding: 8px;">Tema de Aprendizaje</th>
      <th style="text-align: center; padding: 8px;">Veo3</th>
      <th style="text-align: center; padding: 8px;">Wan2.2</th>
      <th style="text-align: center; padding: 8px;">Code2Video (Nuestro)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center; vertical-align: middle; font-weight: bold;">Problema de Hanoi</td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/veo/Hanoi.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/wan/Hanoi.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/code2video/Hanoi_4K_SpeedUp.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
    </tr>
    <tr>
      <td style="text-align: center; vertical-align: middle; font-weight: bold;">Modelo de Lenguaje Grande (LLM)</td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/veo/LLM.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/wan/LLM.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/code2video/LLM_speed.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
    </tr>
    <tr>
      <td style="text-align: center; vertical-align: middle; font-weight: bold;">Series de Fourier Puras</td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/veo/fourier.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/wan/fourier.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
      <td>
        <div style="width: 320px; aspect-ratio: 16 / 9; overflow: hidden; margin: auto;">
          <img src="assets/videos/code2video/fourier_speed.gif" style="width: 100%; height: 100%; object-fit: cover;">
        </div>
      </td>
    </tr>
  </tbody>
</table>
</p>

---

## 🔥 Actualizaciones
**¡Cualquier contribución es bienvenida!**

- [x] [2025.11.25] ¡Nuestro Code2Video ha alcanzado las 1000 estrellas!
- [x] [2025.11.06] Optimizamos `requirements.txt`, lo que resultó en una reducción del 80-90% en el tiempo de instalación. ¡Gracias a [daxiongshu](https://github.com/daxiongshu)!
- [x] [2025.10.11] Debido a problemas en [ICONFINDER](https://www.iconfinder.com/account/applications), hemos actualizado los iconos recolectados automáticamente por Code2Video en [MMMC](https://huggingface.co/datasets/YanzheChen/MMMC/tree/main/assets) como alternativa temporal.
- [x] [2025.10.6] Hemos actualizado los videos hechos por humanos (ground truth) y los metadatos para el dataset [MMMC](https://huggingface.co/datasets/YanzheChen/MMMC).
- [x] [2025.10.3] ¡Gracias @_akhaliq por compartir nuestro trabajo en [Twitter](https://x.com/_akhaliq/status/1974189217304780863)!
- [x] [2025.10.2] Lanzamos el artículo en [arXiv](https://arxiv.org/abs/2510.01174), el [código](https://github.com/showlab/Code2Video) y el [dataset](https://huggingface.co/datasets/YanzheChen/MMMC).
- [x] [2025.9.22] Code2Video ha sido aceptado en el **Deep Learning for Code ([DL4C](https://dl4c.github.io/)) Workshop en NeurIPS 2025**.

---

### Tabla de Contenidos
- [🌟 Visión General](#-visión-general)
- [🚀 Inicio Rápido: Code2Video](#-inicio-rápido-code2video)
  - [1. Requisitos](#1-requisitos)
  - [2. Configurar Claves de API de LLM](#2-configurar-claves-de-api-de-llm)
  - [3. Ejecutar Agentes](#3-ejecutar-agentes)
  - [4. Organización del Proyecto](#4-organización-del-proyecto)
- [📊 Evaluación: MMMC](#-evaluación--mmmc)
- [🙏 Agradecimientos](#-agradecimientos)
- [📌 Cita](#-cita)

---

## 🌟 Visión General

<p align="center">
  <img src="figures/first.png" alt="Overview" width="90%">
</p>

**Code2Video** es un **marco de trabajo basado en agentes y centrado en código** que genera **videos educativos** de alta calidad a partir de puntos de conocimiento.
A diferencia de los modelos de texto a video basados en píxeles, nuestro enfoque utiliza **código Manim** ejecutable para garantizar **claridad, coherencia y reproducibilidad**.

**Características Principales**:
- 🎬 **Paradigma Centrado en Código** — código ejecutable como medio unificado tanto para la secuenciación temporal como para la organización espacial de los videos educativos.
- 🤖 **Diseño Modular de Tres Agentes** — El Planificador (expansión de storyboard), el Programador (síntesis de código depurable) y el Crítico (refinamiento del diseño con anclajes) trabajan juntos para una generación estructurada.
- 📚 **Benchmark MMMC** — el primer benchmark para la generación de video impulsada por código, cubriendo 117 temas de aprendizaje seleccionados, inspirados en 3Blue1Brown, y abarcando diversas áreas.
- 🧪 **Evaluación Multidimensional** — evaluación sistemática de eficiencia, estética y transferencia de conocimiento de extremo a extremo.

---

## 🚀 Inicio Rápido: Code2Video

<p align="center">
  <img src="figures/approach.png" alt="Approach" width="85%">
</p>

### 1. Requisitos

```bash
cd src/
pip install -r requirements.txt
```

Aquí está la [guía oficial de instalación](https://docs.manim.community/en/stable/installation.html) para [Manim Community v0.19.0](https://www.manim.community/), para ayudar a todos a configurar el entorno correctamente.

### 2. Configurar Claves de API de LLM

Rellena tus **credenciales de API** en `api_config.json`.

* **LLM API**:
  * Requerido para Planificador (Planner) y Programador (Coder).
  * La mejor calidad de código Manim se logra con **Claude-4-Opus**.
* **VLM API**:
  * Requerido para el Crítico (Critic) del Planificador.
  * Para optimización de diseño y estética, proporciona la **API key de Gemini**.
  * La mejor calidad se logra con **gemini-2.5-pro-preview-05-06**.

* **API de Recursos Visuales**:
  * Para enriquecer los videos con iconos, establece `ICONFINDER_API_KEY` desde [IconFinder](https://www.iconfinder.com/account/applications).

### 3. Ejecutar Agentes

Proporcionamos dos scripts de shell para diferentes modos de generación:

#### (a) Cualquier Consulta

Script: `run_agent_single.sh`

Genera un video a partir de un solo **punto de conocimiento** especificado en el script.

```bash
sh run_agent_single.sh --knowledge_point "Linear transformations and matrices"
```

**Parámetros importantes dentro de `run_agent_single.sh`:**

* `API`: especifica qué LLM usar.
* `FOLDER_PREFIX`: prefijo de la carpeta de salida (ej., `TEST-single`).
* `KNOWLEDGE_POINT`: concepto objetivo, ej. `"Linear transformations and matrices"`.

---

#### (b) Modo de Benchmark Completo

Script: `run_agent.sh`

Ejecuta todos (o un subconjunto de) los temas de aprendizaje definidos en `long_video_topics_list.json`.

```bash
sh run_agent.sh
```

**Parámetros importantes dentro de `run_agent.sh`:**

* `API`: especifica qué LLM usar.
* `FOLDER_PREFIX`: prefijo de nombre para guardar las carpetas de salida (ej., `TEST-LIST`).
* `MAX_CONCEPTS`: número de conceptos a incluir (`-1` significa todos).
* `PARALLEL_GROUP_NUM`: número de grupos a ejecutar en paralelo.

### 4. Organización del Proyecto

Estructura de directorio sugerida:

```
src/
│── agent.py
│── run_agent.sh
│── run_agent_single.sh
│── api_config.json
│── ...
│
├── assets/
│   ├── icons/          # caché de recursos visuales descargados vía API de IconFinder
│   └── reference/      # imágenes de referencia
│
├── json_files/         # listas de temas basados en JSON y metadatos
├── prompts/            # plantillas de prompts para llamadas LLM
├── CASES/              # casos generados, organizados por FOLDER_PREFIX
│   └── TEST-LIST/      # ejemplo de resultados de generación multitema
│   └── TEST-single/    # ejemplo de resultados de generación de un solo tema
```

---

## 📊 Evaluación -- MMMC

Evaluamos a lo largo de **tres dimensiones complementarias**:

1. **Transferencia de Conocimiento (TeachQuiz)**

   ```bash
   python3 eval_TQ.py
   ```

2. **Calidad Estética y Estructural (AES)**

   ```bash
   python3 eval_AES.py
   ```

3. **Métricas de Eficiencia (Durante la Creación de Video)**

   * Uso de tokens
   * Tiempo de ejecución


👉 Más datos y scripts de evaluación están disponibles en:
[HuggingFace: Benchmark MMMC](https://huggingface.co/datasets/YanzheChen/MMMC)

---

## 🙏 Agradecimientos

* Los datos de los videos se obtienen de las **[lecciones oficiales de 3Blue1Brown](https://www.3blue1brown.com/#lessons)** y **[Grant Sanderson](https://x.com/3blue1brown)**.
  Estos videos representan el **límite superior de claridad y estética** en el diseño de videos educativos e informan nuestras métricas de evaluación.
* ¡Agradecemos a todos los miembros de **Show Lab @ NUS** por su apoyo!
* Este proyecto se basa en contribuciones de código abierto de la **Manim Community** y el ecosistema más amplio de investigación en IA.
* Recursos visuales de alta calidad (iconos) son proporcionados por **[IconFinder](https://www.iconfinder.com/)** e **[Icons8](https://icons8.com/icons)**, que se utilizaron para enriquecer los videos educativos.

---

## 📌 Cita

Si encuentras útil nuestro trabajo, por favor cítalo:

```bibtex
@misc{code2video,
      title={Code2Video: A Code-centric Paradigm for Educational Video Generation},
      author={Yanzhe Chen and Kevin Qinghong Lin and Mike Zheng Shou},
      year={2025},
      eprint={2510.01174},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2510.01174},
}
```

Si te gusta nuestro proyecto, ¡por favor danos una estrella ⭐ en [GitHub](https://github.com/showlab/Code2Video) para las últimas actualizaciones!
[![Star History Chart](https://api.star-history.com/svg?repos=showlab/Code2Video&type=Date)](https://star-history.com/#showlab/Code2Video&Date)