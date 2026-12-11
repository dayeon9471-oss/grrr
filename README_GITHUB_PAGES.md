# GRRR — GitHub Pages upload

## 업로드
1. ZIP을 압축 해제합니다. ZIP 파일 자체를 업로드하면 안 됩니다.
2. 압축 해제한 폴더 안의 모든 파일과 `assets/` 폴더를 선택해 GitHub 저장소 `dayeon9471-oss/grrr` 최상위에 올립니다.
3. Commit changes를 누릅니다.
4. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /(root) → Save.
5. 배포 주소: https://dayeon9471-oss.github.io/grrr/

`index.html`과 `about.html`은 저장소의 첫 화면에 직접 표시되어야 합니다. 중간에 별도 폴더가 끼면 링크/이미지가 깨질 수 있습니다.

## 용량 최적화
아카이브의 원본 비율·레이아웃은 그대로 유지하고 큰 PNG 이미지를 고화질 WebP로 변환했습니다. HTML에 중복 내장되어 있던 이미지도 `assets/`의 개별 파일로 분리했습니다. 이미지가 깨지지 않으려면 HTML과 `assets/`를 **항상 함께 업로드**해야 합니다.

## 웹사이트 내용 수정
브라우저에서 편집한 변경 사항은 GitHub에 자동 반영되지 않습니다. 수정된 HTML을 내보낸 후 저장소의 해당 파일을 교체해야 합니다.
