# 릴리즈 노트

버전 번호는 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다.

## [1.0.3] - 2026-12-30

### 추가
- **박스 플래그 비트별 표시**: `trun`·`tfhd`·`tkhd`의 `flags(해석)`가 켜진 이름만 나열하던 것을 비트별 표로 변경해, 켜짐/꺼짐과 각각의 의미를 표시
- **꺼진 항목의 실제 적용 값**: 플래그가 꺼져 기본값을 쓰는 항목에 `적용 값`과 출처를 표시(예: `1001 — tfhd의 default_sample_duration`)
  - `trun`은 같은 `traf`의 `tfhd` → 같은 트랙의 `trex` 순, `tfhd`는 `trex`에서 조회. `trex`가 없으면 `알 수 없음`으로 표시
- **샘플 플래그 항목별 표시**: `first_sample_flags`와 `tfhd`·`trex`의 `default_sample_flags`를 `sample_depends_on`, `sample_is_non_sync_sample` 등 7개 항목으로 나눠 값과 의미를 표시

### 수정
- `trex`의 `default_sample_size`에 `bytes` 단위 표시

## [1.0.2] - 2026-10-30

### 추가
- **점검 항목 상세 펼치기**: 미디어 무결성·트랜스코딩 점검 항목에 상세 데이터가 있으면 `상세 N건`이 표시되고, 클릭하면 샘플별 표(최대 100행)가 펼쳐짐
  - mdat/파일 범위 초과·0바이트·오버랩 샘플: 샘플 번호, 오프셋, 크기, 실제 위치(예: `moof @1364 내부`)
  - NAL 잘림·프레임 참조 이상·open GOP·기타 NAL 이슈: 샘플 번호, 파일 오프셋, 키프레임 여부, NAL 구성(예: `SEI(6) + Non-IDR slice(I)`), 내용
- 샘플마다 따로 표시되던 `샘플 #N NAL` 경고 행을 해당 항목의 상세 표로 통합

### 수정
- **fragmented MP4 무결성 검사 오탐**: 첫 번째 mdat만 기준으로 검사해 `moof + mdat`가 반복되는 파일에서 대부분의 샘플이 `샘플 mdat 범위 초과`로 잡히던 문제 → 모든 mdat 범위 기준으로 검사
- **open GOP 키프레임 오탐**: IDR 대신 recovery point SEI + I-slice로 랜덤 액세스 지점을 표시하는 키프레임(H.264 표준 허용)이 `프레임 참조 이상` 오류로 잡히던 문제 → `open GOP 키프레임` 정보 항목으로 집계
- 샘플 인덱스를 ffprobe로 추출한 경우에도 샘플 수가 `(stsz/stco 기준)`으로 표시되던 문구 제거

## [1.0.1] - 2026-10-30

### 추가
- **esds(ES 디스크립터) 해석**: ES_Descriptor / DecoderConfigDescriptor / AudioSpecificConfig / SLConfig를 필드 단위로 표시하고, 코덱 문자열(예: `mp4a.40.2`)이 포함된 한 줄 요약 제공
  - HE-AAC / HE-AACv2(SBR·PS)의 확장 샘플레이트와 core AOT 표시
- **원시 페이로드로만 보이던 박스의 필드 디코딩**
  - 코덱 설정: `avcC`, `hvcC`, `av1C`, `vpcC`(코덱 문자열·프로파일·레벨 요약), `dOps`(Opus), `dac3`(AC-3), `dec3`(E-AC-3)
  - 샘플 엔트리 부가 정보: `btrt`, `pasp`, `colr`, `fiel`, `clap`
  - 테이블: `sdtp`, `stz2`, `sgpd`, `sbgp`
  - 프래그먼트: `tfhd`·`trun` 플래그별 전체 필드와 샘플 플래그 해석, `tfra`, `mfro`
  - 기타: `dref` 하위 `url `/`urn `, `ilst` 항목(`©too` 등)의 `data` 값, `mdat`/`free` 크기
  - `stsd`/`dref`/`meta` 컨테이너의 version/flags/entry_count 표시
- **트랙 종류 표시**: `trak` 라벨을 `트랙(컨테이너)` 대신 `트랙(비디오)`, `트랙(오디오)` 등으로 표시(`hdlr` handler_type 기준)
- 샘플 엔트리(`mp4a`, `avc1`, `hvc1` 등) 박스에 설명 라벨 추가

### 수정
- `stsd` 하위 샘플 엔트리(`mp4a`, `avc1` 등) 안의 자식 박스(`esds`, `avcC`, `btrt` 등)가 트리에 나타나지 않던 문제
  - 오디오 28바이트 / 비디오 78바이트 고정 필드를 건너뛰고 자식 박스를 파싱하도록 수정(QuickTime 사운드 디스크립션 v1/v2 포함)
  - 샘플 엔트리 고정 필드(channelcount, samplerate, width, height, compressorname 등)도 필드로 표시
- 특정 박스의 필드 디코딩이 실패해도 전체 파싱이 중단되지 않고 해당 박스에 `error` 필드로 표시

## [1.0.0] - 2026-10-30

첫 릴리즈.

### 주요 기능
- **컨테이너 구조 시각화**: MP4/MOV(ISO BMFF) 박스 트리와 필드별 `hex → 의미` 주석, Hex 덤프 하이라이트. MKV/WebM, FLV, MPEG-TS, HLS, GIF 파서 포함
- **소스 입력**: 로컬 파일 드래그&드롭 / 파일 선택 / URL 불러오기(최근 URL 기록 드롭다운)
- **서버 미디어 라이브러리**: 파일 업로드·목록·삭제 및 선택 분석, 최대 업로드 크기 환경변수 설정
- **비디오 재생**: 브라우저 재생(URL은 서버 프록시 경유), FLV 코덱 지원 및 재생기 종류 추정
- **ffprobe 분석**: `format` / `streams` 원본 JSON과 요약 카드
- **트랜스코딩 이상 점검 / 무결성 검사**: 해상도·픽셀 포맷·VFR·길이 불일치·faststart 등 점검, 컨테이너별 무결성 검사
- **진행률 표시**: 업로드, 탭 로딩, 파일 분석, 무결성 검사 진행률
- **보안·운영**: URL 불러오기 SSRF 방어, ffprobe/무결성 검사 로깅 및 로그 로테이션

[1.0.3]: https://github.com/flyforme2016/video-analyzer/compare/1.0.2...1.0.3
[1.0.2]: https://github.com/flyforme2016/video-analyzer/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/flyforme2016/video-analyzer/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/flyforme2016/video-analyzer/releases/tag/1.0.0
