# 주석성경 부록 자료 — 1.1.0

- 사용자가 공개 배포를 승인한 성경 앱 부록 자료. 부록 1~15 이전 문자 추출본, 부록 11 컬러 그림 8장.
- 이전 추출 결과를 옮겨 저장했으며, 원본 사진 재대조/성구·역사적·과학적 주장 검증은 아직 하지 않았다. 부록 5, 10은 기존 일부 생략 표시를 유지했다. 부록 12~15를 추가했으며 부록 15는 기존 추출본의 일부 생략 표시를 유지했다. 새 본문의 표는 순서를 유지한 일반 텍스트로 저장했다.
- 이미지 8장은 기존 Library 통합 ZIP의 PNG와 바이트 단위 SHA256 일치. 파일명은 안정적인 ASCII 경로로 정리했다.
- JSON: 부록별 번호, 제목, source_pages, status, items(순번, 제목, 설명, 선택 이미지 경로, 해시).
- DB: appendices(id, title, source_pages, status, note), appendix_items(appendix_id, sort_order, title, text, image_path, image_sha256, image_size_bytes), metadata(key, value). DB 스키마는 보관 및 앱 연동 제안용이며 DATA-SYNC-001의 실제 앱 DB 스키마/manifest 계약은 미확인.
- manifest.json: 자료 목록, 버전, 크기, SHA256. 경로는 data/appendix/ 기준 상대 경로.
- 공개 다운로드 주소: https://raw.githubusercontent.com/GilSeopHan/aikjvplus-data/main/data/appendix/manifest.json
- 공개 저장소의 raw URL은 GitHub 토큰 없이 읽을 수 있다. 기존 비공개 원본 저장소 및 APK/앱 소스는 변경하지 않는다.
- 앱 적용 전 Codex는 실제 스키마/manifest 호환성을 확인하고 토큰 없는 공개 다운로드, SHA256 확인, 저장/오프라인 표시, 그림 확대, 부록 참조 링크를 테스트한다.
- 모든 본문은 기존 문자인식 초안이며 검수 완료 또는 저자 주장의 사실 확인을 뜻하지 않는다.
