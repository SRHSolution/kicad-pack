# kicad-pack

KiCad 10.0.9의 공식 Windows 설치본에서 명령줄 도구 `kicad-cli`가 쓰는 파일만 추린 묶음입니다. 파일은 고치지 않았습니다. voltfive(전 이름 SRHDiode)가 KiCad가 없는 PC에 별도 소프트웨어로 설치할 때 받습니다.

**KiCad 프로젝트가 만들거나 보증한 묶음이 아닙니다.** 창까지 쓰려면 [KiCad의 공식 설치본](https://www.kicad.org/download/)을 받으세요.

*Unmodified subset of the official KiCad 10.0.9 Windows installer: only the files `kicad-cli` needs. Not made or endorsed by the KiCad project. GPL-3.0-or-later; the corresponding source is attached to the same release.*

## 받기

[Releases](https://github.com/SRHSolution/kicad-pack/releases)에 있습니다. `kicad-cli-10.0.9-1`을 받으세요. 앞의 릴리스는 그것을 받는 판의 앱을 위해 그대로 둡니다. `kicad-cli-10.0.6-2`는 KiCad 10.0.6의 것이고, `kicad-cli-10.0.6`에는 3D 모델을 읽는 플러그인이 없어 보드의 3D 그림(`kicad-cli pcb render`)에 부품이 나오지 않습니다.

| 파일 | 무엇 |
|---|---|
| `kicad-cli-10.0.9-1-win32-x64.zip.br` | 명령줄 도구. ZIP을 brotli로 누른 것이다 |
| `kicad-10.0.9-source.tar.gz` | KiCad 10.0.9의 소스 |
| `wxwidgets-`, `cairo-`, `libgit2-…-source.tar.*` | 함께 든 GPL, LGPL 라이브러리의 소스. Open CASCADE는 10.0.6의 것과 판(7.9.2)이 같아 `kicad-cli-10.0.6-2` 릴리스의 `occt-…-source.tar.gz`에 있다 |
| `SHA256SUMS.txt` | 위 파일들의 체크섬 |

심볼, 풋프린트, 3D 모델은 들어 있지 않습니다.

### 3D 부품 모양

`kicad-shapes-10.0.9-3` 릴리스는 명령줄 도구와 다른 묶음이고 라이선스도 다릅니다. KiCad의 공식 3D 모델 7,258개를 화면에 그릴 삼각형 그물로 바꾼 것입니다(44.9 MB). STEP으로 되돌릴 수 없으므로 제조에 쓸 STEP에는 [원본](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/10.0.9)을 쓰세요.

*Triangle meshes for display, converted from the official KiCad 10.0.9 3D models. CC-BY-SA 4.0 with the KiCad library exception.*

## 라이선스

아래는 명령줄 도구의 것입니다. 3D 부품 모양은 CC-BY-SA 4.0과 KiCad 라이브러리의 설계 예외를 따르고, 그 글은 [LICENSE-3d-shapes.md](LICENSE-3d-shapes.md)와 묶음의 `LICENSE.md`에 있습니다.

- KiCad는 GPL-3.0-or-later입니다([LICENSE](LICENSE)). KiCad에 든 다른 코드의 라이선스는 [COPYRIGHT.txt](COPYRIGHT.txt)에 있습니다
- 함께 든 라이브러리의 이름, 판, 라이선스, 소스의 주소와 들어 있는 파일의 목록은 [CONTENTS.txt](CONTENTS.txt)에 있습니다. 묶음 안의 `README.txt`와 같습니다
- 누구나 이 묶음을 복사하고 고치고 다시 나눠 줄 수 있습니다. voltfive의 약관은 이 묶음에 적용되지 않습니다
- 라이브러리를 KiCad가 묶은 방법은 KiCad 소스의 `vcpkg.json`, `vcpkg-configuration.json`과 [kicad-vcpkg-registry](https://gitlab.com/kicad/packaging/kicad-vcpkg-registry)에, Windows에서 묶는 스크립트는 [kicad-win-builder](https://gitlab.com/kicad/packaging/kicad-win-builder)에 있습니다
