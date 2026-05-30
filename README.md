# HEAVEN 체크리스트 서버 버전

이 버전은 Netlify Functions + Netlify Blobs를 사용해서 체크리스트 이미지를 서버에 JPG로 저장한 뒤 실제 이미지 URL을 만들어줍니다.

파일 구조:
- index.html: 체크리스트 화면
- netlify/functions/save-image.js: JPG를 서버 저장소에 저장
- netlify/functions/image.js: 저장된 JPG를 실제 이미지로 보여줌
- netlify.toml: Netlify 설정
- package.json: 서버 기능에 필요한 패키지

주의:
- 생성된 체크리스트 이미지는 Netlify Blobs에 저장됩니다.
- 이미지 링크를 아는 사람은 해당 이미지를 볼 수 있습니다.
