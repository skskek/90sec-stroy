# 역사 쇼츠 첫 프레임(썸네일) 프롬프트 키트

이 파일은 Claude Code가 읽는 규칙서다. 대본을 주면 이 규칙대로 썸네일 카피, 이미지 프롬프트, 텍스트 오버레이 스펙을 만든다.

---

## 0. 사용법 (Claude Code에 입력)

```
thumbnail-prompts.md 규칙대로 썸네일 설계해줘.

[대본]
(90초 대본 붙여넣기 또는 파일 경로)

[영상 자료]
- 주인공 외형: (예: 30대 조선 문관, 흑립, 남색 도포, 각진 턱)
- 핵심 장면 3개: (본편에서 가장 강한 장면)
- 레퍼런스 이미지: (본편 캐릭터 캡처 경로 — 이미지 생성 시 함께 첨부)
- 시대: (예: 조선 전기 / 임진왜란 / 조선 후기)
```

Claude Code 출력 형식:
1. 추천 유형 1개 + 대안 1개, 각각 이유 한 줄
2. 유형별 훅 카피 3안
3. 이미지 프롬프트 A (한글 텍스트 포함), B (텍스트 없음)
4. 텍스트 오버레이 스펙

---

## 1. 공통 규칙

### 규격
- 1080×1920 (9:16). 첫 프레임 = 썸네일.
- 텍스트 안전 영역: 화면 높이 10%~72%. 하단 25%는 제목·채널명 UI, 우측 12%는 좋아요·댓글 버튼에 가려진다.

### 카피 규칙
- 2~3줄, 줄당 12자 이내. 강조 단어는 1개만 노란색.
- 대본에 없는 사실 금지. 숫자·인물·연도는 대본과 일치시킨다.
- 과장은 의문형으로 처리한다 ("비밀은?", "인물은?"). 단정형 허위 금지.
- 강한 단어 우선: 최대, 단 1명, 전무후무, 끝내, 숨겨진, 아무도 몰랐던, 절대.

### 고증 규칙
- 의복·관모·무기는 시대에 맞춘다. 조선 관복을 중국·일본 복식과 섞지 않는다.
- 왕: 익선관 + 곤룡포(용 보). 문관: 흑립 또는 사모 + 단령/도포. 수군 장수: 두정갑 + 투구.

### 스타일 블록 (모든 이미지 프롬프트 끝에 그대로 붙인다)

```
Korean historical webtoon-style animation, semi-realistic anime illustration, bold clean line art, cinematic dramatic lighting, strong rim light, high contrast, rich saturated colors, historically accurate Joseon dynasty costume, highly expressive face, vertical 9:16 composition, 1080x1920, YouTube Shorts thumbnail, sharp focus on the main character's face, eye-catching
```

본편 캐릭터 캡처를 레퍼런스로 첨부하고 아래 문장을 추가한다:

```
Keep the character's face, hairstyle, costume and art style identical to the attached reference image.
```

### 네거티브 (지원하는 툴만)

```
blurry, low resolution, extra fingers, deformed hands, distorted face, modern clothing, Chinese or Japanese costume on Joseon characters, watermark, logo, random text, misspelled text, cropped head
```

### 한글 텍스트 처리
- 프롬프트 A: GPT Image, Nano Banana Pro, Ideogram처럼 한글 렌더링이 되는 툴용. 오타가 잦으므로 결과를 반드시 확인한다.
- 프롬프트 B: 텍스트 없는 이미지를 생성하고 CapCut이나 Canva에서 텍스트를 얹는다. 가장 안정적이다.

---

## 2. 유형 01 — 상단 2줄 후킹형 (미스터리·사건)

**언제:** 미해결 사건, 왕실 비밀, 수수께끼 죽음.

**레이아웃**
- 상단 0~28%: 검정 배너. 1줄은 노란 박스에 검정 글자, 2줄은 흰 글자.
- 하단 72%: 주인공 상반신 중앙. 놀란 표정. 빛나는 소품, 흩날리는 문서.

**카피 공식:** `[대상] 최대 [미스터리]` / `[N초 만에] 밝혀진 [진실]!`

**프롬프트 A (텍스트 포함)**
```
The top 28% of the frame is a solid black banner. Inside the banner, two lines of thick bold Korean sans-serif text: line 1 "{카피1}" in black letters on a bright yellow highlight box, line 2 "{카피2}" in white letters. Below the banner: {인물 외형}, chest-up, centered, shocked expression with wide eyes and open mouth, holding {핵심 소품} that glows with golden light illuminating the face from below, old papers flying through the air, dim Joseon palace interior with candles in the background. {스타일 블록}
```

**프롬프트 B (텍스트 없음)**
```
The top 28% of the frame is an empty solid black area with no text. Below it: {인물 외형}, chest-up, centered, shocked expression with wide eyes and open mouth, holding {핵심 소품} that glows with golden light illuminating the face from below, old papers flying through the air, dim Joseon palace interior with candles in the background. No text anywhere. {스타일 블록}
```

**예시:** 카피1 "조선 왕실 최대 미스터리" / 카피2 "30초 만에 밝혀진 진실!" / 인물 "a young Joseon official in black gat and navy robe with golden dragon embroidery" / 소품 "an old secret document"

---

## 3. 유형 02 — 인물 대립 VS형 (라이벌·전쟁)

**언제:** 전투, 라이벌, 국가 대 국가, 정적 대결.

**레이아웃**
- 대각선 번개로 화면을 좌우 분할한다. 좌측은 아군(차가운 청색 톤, 거친 파도), 우측은 적(붉은 화염 톤).
- 상단 50%: 두 장수가 서로 노려본다.
- 중앙 45~65%: 메인 카피 2줄 + 소제목 1줄.
- 65~72% 높이: 좌우 진영 라벨 박스 (좌 청색, 우 적색).
- 하단: 양측 함선이나 군대.

**카피 공식:** `[범위]상` / `[강한 수식어] [사건]` / `[숫자 대비], 비밀은?`

**프롬프트 A**
```
Split-screen composition divided diagonally by a bright yellow lightning bolt. Left side: {아군 인물}, fierce determined expression, cold blue stormy tones with huge crashing waves and {아군 함선/군대}. Right side: {적 인물}, angry shouting expression, red and orange tones with burning fire and {적 함선/군대}. The two leaders face each other in the upper half. In the center, large thick bold Korean text with heavy black outline: "{카피1}" in white, "{카피2}" in yellow, and a smaller subtitle "{소제목}" in white. Small label boxes near the lower middle: left blue box "{아군 라벨}", right red box "{적 라벨}". {스타일 블록}
```

**프롬프트 B**
```
Split-screen composition divided diagonally by a bright yellow lightning bolt. Left side: {아군 인물}, fierce determined expression, cold blue stormy tones with huge crashing waves and {아군 함선/군대}. Right side: {적 인물}, angry shouting expression, red and orange tones with burning fire and {적 함선/군대}. The two leaders face each other in the upper half. Leave the center band (45%-65% of the height) visually simple with smoke and sparks so text can be placed there later. No text anywhere. {스타일 블록}
```

**예시:** 카피1 "세계 역사상" / 카피2 "전무후무한 대첩" / 소제목 "기적의 13대 133, 비밀은?" / 라벨 "조선 수군" / "왜군" / 아군 "a Joseon naval commander in dujeong-gap armor and helmet holding a sword" / 적 "a Japanese samurai general in red lacquered armor with crescent helmet crest"

---

## 4. 유형 03 — 거대 숫자 + 긴박한 순간형 (비화·사건)

**언제:** 숨겨진 영웅, "단 1명", "3일 만에", "10만 대군" 같은 숫자가 핵심인 이야기.

**레이아웃**
- 상단 8~16%: 맥락 소제목 1줄 (흰 글자).
- 16~38%: 거대 숫자. 화면 폭 70%, 금색 불꽃 글로우. 숫자는 작은따옴표로 감싼다 (단 '1'명).
- 38~45%: 질문형 1줄 (흰 글자).
- 하단: 주인공 전경 + 권위자(왕 등) 후경. 불씨 파티클.

**카피 공식:** `[맥락]` / `단 'N'[단위]` / `[권위자]도 [반응]한 [대상]은?`

**프롬프트 A**
```
At the top, a line of bold white Korean text "{소제목}". Below it, gigantic glowing Korean text "{숫자 카피}" in metallic gold with burning fire glow and orange sparks, filling 70% of the frame width. Below that, bold white Korean question text "{질문 카피}". Lower half of the frame: {주인공} in the foreground holding {소품}, tense serious expression, and {권위자} seated on a throne in the background, watching intently. Red and gold palace hall, floating embers. {스타일 블록}
```

**프롬프트 B**
```
The upper 45% of the frame is a dark smoky area with floating embers and a warm orange glow, empty and suitable for large text later. Lower half of the frame: {주인공} in the foreground holding {소품}, tense serious expression, and {권위자} seated on a throne in the background, watching intently. Red and gold palace hall. No text anywhere. {스타일 블록}
```

**예시:** 소제목 "전쟁을 막은 조선의 천재" / 숫자 "단 '1'명" / 질문 "세종도 감탄한 인물은?" / 주인공 "a Joseon scholar-official in black gat and blue robe" / 소품 "an unrolled scroll" / 권위자 "King Sejong in red royal robe with golden dragon emblem and ikseongwan crown"

---

## 5. 유형 04 — 인물 클로즈업 + 대사형 (설·야사)

**언제:** 궁중 암투, 야사, 비밀 편지, 감정이 강한 1인 서사.

**레이아웃**
- 상단 0~55%: 인물 얼굴 클로즈업. 땀방울, 불안한 눈빛, 시선은 카메라. 횃불 역광.
- 55~72%: 큰따옴표 대사 2줄 (흰 글자, 검정 외곽선).
- 손에 이야기 핵심 소품을 든다 (비녀, 편지, 옥새 등).

**카피 공식:** `"[금지/경고/고백 대사]"` — 2줄, 명령형이나 고백형.

**프롬프트 A**
```
Close-up of {인물 외형}, face filling the upper half of the frame, anxious frightened expression, sweat drops on the forehead, eyes looking directly at the viewer, holding {핵심 소품} near the face. Warm flickering torchlight from behind, dark palace corridor with wooden lattice doors. In the lower-middle of the frame, two lines of large bold Korean text in white with thick black outline: "“{대사1}" and "{대사2}”". {스타일 블록}
```

**프롬프트 B**
```
Close-up of {인물 외형}, face filling the upper half of the frame, anxious frightened expression, sweat drops on the forehead, eyes looking directly at the viewer, holding {핵심 소품} near the face. Warm flickering torchlight from behind, dark palace corridor with wooden lattice doors. The lower-middle area of the frame is a darker, simple area of the character's robe and shadow, suitable for text later. No text anywhere. {스타일 블록}
```

**예시:** 대사 "“절대 이 문서를" / "왕에게 보이지 마라”" / 인물 "a Joseon court lady with neat chignon hair and red hanbok" / 소품 "a golden binyeo hairpin"

---

## 6. 텍스트 오버레이 스펙 (프롬프트 B 사용 시)

| 항목 | 값 |
|---|---|
| 폰트 (무료 상업용) | 검은고딕(Black Han Sans), Gmarket Sans Bold, 배민 도현체 |
| 메인 카피 크기 | 110~150px (1080px 폭 기준) |
| 거대 숫자 (유형 03) | 320~420px |
| 기본 색 | 흰색 #FFFFFF |
| 강조 색 | 노랑 #FFD400 (유형 03은 금색 그라디언트 #FFE27A → #FF9A1F) |
| 외곽선 | 검정 10~14px |
| 그림자 | 검정 60%, 아래 6px, 블러 12px |
| 상단 배너 (유형 01) | 검정 #000000 85%, 높이 28% |

---

## 7. 영상 첫 프레임으로 넣는 법

1. 썸네일 이미지를 편집 타임라인 맨 앞 0.0~0.8초에 배치한다.
2. 같은 이미지를 image-to-video 툴의 시작 프레임으로 넣어 본편 첫 컷을 생성한다. 그러면 썸네일에서 본편으로 끊김 없이 이어진다.
3. 텍스트는 0.8초 후 0.2초 동안 페이드아웃한다. 첫 1초 내레이션은 카피와 같은 문장으로 시작한다.
4. YouTube 앱 업로드 시 썸네일 선택 화면에서 0초 프레임을 지정한다.

---

## 8. 업로드 전 체크리스트

- [ ] 휴대폰 화면 크기로 축소해도 카피가 1초 안에 읽힌다.
- [ ] 카피가 하단 25%, 우측 12% UI 영역을 침범하지 않는다.
- [ ] 한글 오타가 없다 (프롬프트 A 결과물은 특히 확인).
- [ ] 썸네일 캐릭터와 본편 캐릭터가 같은 얼굴이다.
- [ ] 카피의 숫자·인물·사실이 대본과 일치한다.
- [ ] 복식·관모가 시대에 맞다.
