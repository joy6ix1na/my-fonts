# my-fonts

웹과 앱에서 공통으로 쓰는 폰트 파일을 jsDelivr CDN으로 제공하기 위한 저장소입니다.

## TeX Gyre Termes (영문)

Times 계열 서체를 복원한 무료 폰트입니다. Regular 400, Bold 700, Italic, Bold Italic이 있습니다.

### 웹에서 쓰기

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/joy6ix1na/my-fonts@1.0.0/tex-gyre-termes/tex-gyre-termes.css">
```

```css
font-family: "TeX Gyre Termes", serif;
```

한글 Pretendard와 함께 쓸 때:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/pretendard@1.3.9/dist/web/static/pretendard.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/joy6ix1na/my-fonts@1.0.0/tex-gyre-termes/tex-gyre-termes.css">
```

```css
font-family: "TeX Gyre Termes", Pretendard, -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
```

### 앱에서 쓰기

`tex-gyre-termes/` 폴더의 `.otf` 파일을 앱에 포함하고, 라이선스 파일(`GUST-FONT-LICENSE.txt`)도 함께 넣습니다.

## 라이선스와 출처

- 폰트: TeX Gyre Termes 2.004, Bogusław Jackowski, Janusz M. Nowacki (GUST e-foundry)
- 라이선스: GUST Font License (LaTeX Project Public License 1.3c 기반). `tex-gyre-termes/GUST-FONT-LICENSE.txt` 참고
- 출처: CTAN `fonts/tex-gyre/opentype`, `fonts/tex-gyre/doc`
- 이 저장소의 `.otf`, `MANIFEST`, `README-TeX-Gyre-Termes.txt`, 라이선스 파일은 원본을 수정 없이 그대로 담았습니다. `tex-gyre-termes.css`만 이 저장소에서 추가한 파일입니다.
