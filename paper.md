---
title: 'LecturePad: A zero-infrastructure browser application for real-time lecture annotation with sequential text revelation'
tags:
  - JavaScript
  - education
  - lecture annotation
  - presentation tool
  - PDF annotation
authors:
  - name: Takeshi Sato
    orcid: 0009-0006-9156-8655
    affiliation: 1
affiliations:
  - name: Kyoto Pharmaceutical University, Kyoto, Japan
    index: 1
date: 10 May 2026
bibliography: paper.bib
---

# Summary

LecturePad is an open-source, browser-based lecture annotation tool distributed as a single HTML file. It requires no installation, no user account, and no server infrastructure. Educators open the file in any modern browser to annotate PDF slides or write on a whiteboard canvas using pen, text, shape, and pointer tools. LecturePad runs entirely client-side using pdf.js [@pdfjs] for rendering and jsPDF [@jspdf] for export; all data remains on the local machine.

In Type mode, the educator prepares answer text in advance and reveals it during class one token at a time, with one press of the spacebar for each token. English text is revealed word by word; Japanese (and other CJK) text is revealed character by character. Type mode follows the segmenting principle of multimedia learning [@mayer2009; @mayer2001], which holds that learners achieve deeper understanding when information is presented in user-paced segments rather than as a continuous unit. A separate presenter window (Present mode) displays only the canvas to the projector, while the educator retains access to the full control interface, including the prepared answer text. Students perceive the text as being typed in real time, while the educator can face the class and speak without interruption.

A problem statement and the worked answer below it are both scaled down when they share one projected screen. LecturePad lets the educator pin the problem statement by dragging a rectangle around it. The pinned statement is shown in a Present window of its own, or in one part of a split window whose other part follows the explanation as it is written.

LecturePad also supports multi-tab workspaces, configurable board sizes, freehand drawing, geometric shapes, rich text annotations with per-character color and bold/italic formatting, brackets, image import, a fading laser pointer, annotation locking, copy/paste, undo/redo, zoom, PDF export, and session save/restore.

# Statement of Need

In language and science courses, educators frequently present model answers step by step. Students who engage with the material during class perform better than students who only listen to it [@freeman2014; @prince2004], and a model answer written out word by word on a blackboard gives them time to follow each step. Typing the answer live introduces errors and turns the educator toward the screen. A prepared slide removes both problems, but it shows the answer as one block, and the segmenting principle holds that learners understand more when the presentation is divided into segments that they can follow at their own pace [@mayer2009; @brame2016].

LecturePad was written to let an educator who teaches from a projected screen set the pace at which a model answer appears, as on a blackboard. The prepared answer is revealed at the pace of the explanation, and the controls and the prepared text stay on the screen of the educator. The whole application is one HTML file that opens in a browser without installation, account or server.

# State of the Field

PowerPoint and Keynote can animate text by word, but the animation is built into a slide before the lecture, and the interval between words is set by a timer rather than by the presenter. MetaMoJi Note [@metamoji] and GoodNotes [@goodnotes] provide pen input and PDF annotation on tablets and require platform-specific installation and paid licenses. Xournal++ [@xournalpp] is an open-source desktop application for pen-based annotation. None of these three tools reveals prepared text token by token on a page that is being annotated.

# Software Design

LecturePad is a single HTML file (~2800 lines) with embedded CSS and JavaScript. Two external libraries are loaded from CDN: pdf.js [@pdfjs] for PDF rendering and jsPDF [@jspdf] for PDF export. A service worker caches all resources for offline PWA operation.

Two layered HTML5 `<canvas>` elements separate the static background (PDF or whiteboard) from annotations, allowing independent redraw. Present mode opens one or more browser windows that read canvas content via `window.opener` at display refresh rate. A pinned area is held as a snapshot of the canvas, which keeps the problem statement on screen after the educator moves to another page. Type mode opens a separate popup window for controls, keeping the main toolbar stable and preventing Present window jitter.

Text annotations use a runs-based data model where each annotation contains an array of styled segments, enabling per-character color and bold/italic formatting. A contentEditable div provides the editing interface with real-time canvas preview. Type mode maintains per-tab text boxes, each tokenized into words or CJK characters. All state is persisted to IndexedDB for automatic session recovery.

# Research Impact Statement

LecturePad has been used in English composition and pharmaceutical science courses at Kyoto Pharmaceutical University. In these courses, model answers were revealed word by word in step with the spoken explanation, in the way that they would be written on a blackboard. Courses in which answers are built up line by line, such as mathematics and programming, can use Type mode in the same way. LecturePad needs no installation or account, and an educator without institutional IT support can start using it by opening one file.

# AI Usage Disclosure

Generative AI (Claude, Anthropic; Claude Opus models) was used to write the JavaScript code from the design and specifications of the author, and to edit the English of this manuscript. The software concept, the architecture, the specification of every feature and the pedagogical rationale come from the author, based on more than twenty years of teaching. The author tested each version in class, reviewed and modified all AI-generated code and text, and takes full responsibility for the software and the manuscript.

# Software Availability and Use

LecturePad is available at [https://github.com/takeshi-sato-dev/lecturepad](https://github.com/takeshi-sato-dev/lecturepad) under the GPL-3.0 License. Download `LecturePad.html` and open it in a browser. No build step is required. Usage instructions are provided in the repository README.

# Author Contributions

T.S. conceived, designed, and developed the software, and wrote the manuscript.

# References
