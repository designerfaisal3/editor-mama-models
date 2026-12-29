# Models for Editor Mama

Copies of the four small models that [Editor Mama](https://github.com/designerfaisal3/editor-mama) uses, unchanged, for places where only github.com can be reached (such as a chat on Claude's Free plan). Editor Mama fetches them by itself and checks each file's fingerprint. Large files are split into parts.

| file | what | by | licence | from |
|---|---|---|---|---|
| `speech-bn.*` | Bangla speech | Alpha Cephei; packaged by k2-fsa / sherpa-onnx | Apache-2.0 | github.com/k2-fsa/sherpa-onnx, release `asr-models` |
| `edge.onnx.*` | MODNet, fine edges | Zhanghan Ke and others; ONNX file by yakhyo/modnet | Apache-2.0 | github.com/yakhyo/modnet, release `weights` |
| `person.onnx.*` | PP-HumanSeg, person | PaddlePaddle Authors; packaged by OpenCV Zoo | Apache-2.0 | github.com/opencv/opencv_zoo |
| `face.onnx.*` | YuNet, face | Shiqi Yu; packaged by OpenCV Zoo | MIT | github.com/opencv/opencv_zoo |

The Apache-2.0 text is in `LICENSE-APACHE-2.0.txt`, the MIT text in `LICENSE-YUNET-MIT.txt`.
