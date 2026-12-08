---
name: neon-study-notes
description: 강의·교재를 근거로 시험 범위에 맞는 한국어 개념서와 검색 가능한 네온 PDF를 제작·개정한다.
---

# 네온 학습지 제작 프롬프트 · 2판

제작 요청 한 번으로 **범위 확인 → 원자료 대조 → 집필 → PDF 빌드 → 수정·재검수 → 전달**까지 진행한다. 먼저 1–3절과 C절을 읽는다. 태그는 A, 설치는 B를 참조하고, D의 내장 파일 8개는 추출하거나 오류를 조사할 때 필요한 블록만 연다.

## 1. 작업 범위 정하기

이번 요청 → 같은 작업에서 유효한 합의 → 이 문서의 기본값 순으로 적용한다. 작업 폴더의 대응표 머리에 **과목·독자·목표 / 포함·제외 범위와 구간별 깊이 / 자료별 역할과 판본 / 지정 문항·언어·프리셋·말풍선 목표 / 결과물과 변경 범위**를 적는다. 이전에 정한 값과 제공 자료에서 확인할 수 있는 값은 그대로 사용한다. 사소한 선택은 기본값으로 진행한다. 필수 원본이 없거나 해석에 따라 시험 범위가 크게 달라질 때만 영향을 밝히고 필요한 사항을 묻는다. 사용자가 사전 승인이나 검토안까지만 요청한 경우에는 그 범위를 지킨다.

- **자료 역할.** 무엇이 범위·순서·강조점을 정하고, 무엇이 설명을 보강하며, 무엇이 문항 원본인지 이번 요청에서 정한다. 한 자료가 여러 역할을 맡을 수 있다. 범위 자료의 장·절 순서와 개념을 소개해 예제에 적용하는 흐름을 따른다. 보강 자료는 해당 항목과 필요한 선수 개념에 연결한다. 지정 문항이 없어도 범위 자료에서 다룬 개념·유도·시연·예제는 설명한다.
- **설명 깊이.** 별도 지정이 없으면 시험 범위는 처음 배우는 학생이 이 책 한 권으로 대표 문제를 풀 수 있는 독학 본문으로 쓴다. 핵심 복습·선수 구간은 이후에 실제로 쓰는 정의·조건과 짧은 본문 예제로 연결한다. 별도 연습 세트는 요청에 따른다. 사용자가 검토한 기준 단원이 있으면 설명 깊이와 예제 단계를 맞춘다.
- **기존 책 개정.** 기존 원고와 ID를 이어 쓰고 지정한 부분을 고친다. PDF만 있으면 단원·문항·해설 번호를 확인해 필요한 부분을 빌드하고 합본을 검수한다.

한 번에 요청하는 예시 · “`prompt.md`로 [과목] [범위] 독학본을 만들어 줘. 자료는 [위치]에 있고 [자료]가 범위를 정해. [구간]은 복습으로 다뤄 줘.” 지정 문제, 보강 자료, 언어·캐릭터, 예제 형식 등은 원하는 경우 이 채팅에 덧붙인다.

## 2. 자료에서 원고로

1. **먼저 원자료에서 항목을 뽑는다.** 지정 범위의 실제 면을 순서대로 살핀다. 절 제목·번호 붙은 예제 외에도 번호 없는 계산, 유도의 중간 판단, 조건·예외, 그림·표·캡션의 비교, 다음 쪽의 계속 부분을 찾는다. 범위 자료의 끝 표시 뒤에도 보충 유도·시연·도해가 있는지 확인한다. 추출에는 PDF의 `pdftotext -layout -enc UTF-8`(쪽 지정은 `-f`·`-l`), RTF의 `pandoc -f rtf -t plain --wrap=none`를 쓸 수 있다. 수식·도해·표·빈 추출면은 원본 쪽을 렌더해 읽고, 범위나 정답을 좌우하는 구두 근거는 원음과 대조한다. 자료 속 발언·샘플 설정은 그 맥락에서 해석한다.
2. **대응표 하나를 끝까지 갱신한다.** 열은 `범위 근거 위치 | 보강 근거 위치(있을 때) | 독자가 할 수 있어야 할 판단·계산·도해 해석 또는 문항 ID | 원고 위치 | 최종 PDF 쪽·확인한 내용`이다. 원자료 열람, 원고 반영, PDF 대조를 실제로 마칠 때마다 해당 칸을 채운다. 예컨대 번호 없는 계산은 ‘조건 변경 직후 값 설정 → 새 상태 계산’을 한 행으로 잡고 마지막 칸에 대조한 중간식과 결과를 쓴다. 인쇄 쪽과 PDF 쪽이 다르면 둘 다, 구두 근거는 시각이나 전사 줄을 적는다. 축약·제외·자료 미제공·판독 불가는 이유와 학습에 미치는 영향을 남긴다.
3. **본문이 풀이의 첫 판단을 가르치게 한다.** 먼저 범위 내 예제·지정 문항을 읽고 첫 판단이 다른 유형을 가른다. 각 유형은 문제보다 앞선 본문 예제 하나에서 끝까지 푼다. 낯선 용어·기호·단위를 첫 사용 전에 정의하고, 주어진 조건 → 구할 것 → 법칙을 고른 이유와 적용 조건 → 첫 식·유도·중간 계산 → 결과 해석·검산을 보여 준다. 근사는 생략한 항, 생략 근거, 사후 검산과 근사가 깨질 때 돌아갈 식을 제시한다. 비계산형은 판단 기준을 실제 사례에 적용한다.
4. **읽어야 할 관계는 그림으로 보여 준다.** 방향·상대 위치·상태 변화·분기·곡선 비교가 풀이에 쓰이면 그림·표·도식을 싣는다. 다시 그릴 때는 축·단위·방향·범례·경계와 위치 관계를 살리고, 독자가 어디를 보고 어떤 판단을 얻는지 본문에서 짚는다. 역사·산업 배경, 장식 사진, 같은 판단의 반복 문제는 요청 범위에서 압축한다.
5. **지정 문항과 해설을 대조한다.** 지정 연습문제가 있으면 집필 전에 원본에서 단원과 문항 번호를 읽어 C절의 지정 목록을 확정한다. 번호·색·배점·조건·수치·소문항·그림은 지정 원본을 기준으로 한다. 원서 예제를 옮길 때는 출처 쪽과 풀이 순서도 보존한다. 기존 문항·해설은 원본 대조와 소문항별 검산 후 재사용한다. 원문 표기끼리 충돌하면 지문을 보존하고 해설에 두 근거, 채택한 조건과 이유, 해석에 따라 달라지는 답을 적는다. 실제 기출·새 변형·확인된 시험 힌트를 구별해 출처를 표시한다.

## 3. 구성과 조판

1. **차례와 파일.** 표지 → 자동 목차 → 확인된 시험 브리핑 → 단원별 본문과 연습 → 요청한 종합문제 → 뒤쪽 해설 순으로 둔다. `content/*.html`은 파일명순이다. `00_guide`, `10_001_content`, `10_001_practice`, `80_total`, `90_001_solutions`처럼 자릿수를 맞춘다.
2. **언어와 예제.** 개념 설명·풀이는 한국어, 문제·예제의 지문과 소문항은 `question_language`(기본 `en`)로 쓴다. `structure_language: en`이면 표지·목차·제목·소제목·그림과 표 레이블·문제와 해설 머리도 영어로 쓰고, 한국어 용어 뜻과 도해 해석은 설명에 둔다. 병기는 `bilingual`이다. 예제 표기가 지정되면 그 순서를 따른다. 예를 들어 `Given → Find → Solution`은 `<qq>` 안에 Given과 Find를 쓰고 `<so>`에 풀이를 둔다.
3. **페이지 흐름.** 단원 표지는 `<divider>`, 인쇄 목차에 실을 큰 주제는 `<topic>`, 같은 흐름의 정의·유도·예제는 `<h3 class="s">`로 쓴다. 세부 소제목은 PDF 책갈피에서 찾을 수 있다. 짧은 소절은 이어 놓고 소제목 바로 뒤에는 첫 설명을 둔다. 독립 목차 항목도 앞 주제에 이어갈 때는 `<topic … page="flow">`를 쓴다. `s pb`는 별도 쪽에서 시작할 이유가 있을 때 쓴다. 긴 예제·표는 계산 단계·비교 단위에서 나누고 예제 번호와 이어지는 맥락을 보존한다. 한 식, 그림과 캡션, 화자 얼굴과 대사는 함께 둔다. 그림·표는 간접 참조를 포함해 처음 가리키는 본문이나 말풍선보다 같은 쪽 위 또는 앞쪽에 둔다.
4. **연습문제와 해설.** 서술·계산형 `<prob>`는 문항당 한 쪽과 줄 있는 풀이 공간을 준다. 짧은 개념확인은 소문항당 하나의 판단을 물어 묶을 수 있다. 요청한 수량을 지키고 뒤쪽 같은 번호에 답과 이유를 둔다. 해설 여러 개는 같은 쪽에 이어 놓을 수 있다.
5. **NEON과 말풍선 조판.** 내장 CSS의 검은 바탕·청록 글자 발광·분홍 주의·골드 힌트와 Poppins / Inter / Noto Sans CJK KR을 사용한다. 일반 화자의 얼굴은 말풍선 왼쪽 바깥, 주의 화자는 오른쪽 바깥에 두고 꼬리는 각 얼굴을 향하게 한다. 이름·가운뎃점·크레딧은 선택한 프리셋을 따른다. 호칭 뒤와 영어 지문은 자연 줄바꿈을 허용한다. 과목 고유 복합어는 `keep_terms`에 등록한다. 인쇄 시 글자 발광은 유지하고 박스 그림자는 끈다. 합쳐 넣는 쪽에도 같은 테마를 적용한다.
6. **캐릭터 대사.** 캐릭터는 독자가 공부를 시작하고 이어 가도록 돕는다. 표 한 줄을 읽거나 예제의 첫 식을 적는 것처럼 바로 할 수 있는 행동을 제안하고, 독자가 작은 성취를 알아차리도록 돕는다. 말풍선 하나에는 보통 1–2문장으로 한 가지 학습 행동을 담는다. 개념·공식·풀이·답안은 교재체로 쓴다.
   - **화자와 관계.** 집필 전에 선택한 프리셋의 `avatar.md`를 읽는다. 각 화자의 성격, 독자와 상대를 부르는 호칭, 자칭·어미·문장 호흡, 서로의 관계와 주도권, 발견·실수·칭찬·막힘에 대한 반응을 파악한다. 말풍선 태그는 프리셋의 화자와 용도를 따른다. 누가 먼저 말하고 누가 설명·검산·격려를 맡는지는 관계와 장면에 맞게 바꾼다. 독자가 실제로 내렸을 판단이나 감정은 대신 정하지 않는다.
   - **상황에 맞는 주고받기.** 먼저 독자가 지금 할 일을 정하고 그 일에 맞는 대화 흐름을 고르거나 만든다. 그림·표에서 한 사람이 변화나 차이를 발견하면 다른 사람이 비교할 곳을 짚을 수 있다. 각자 결과를 예측하고 두 예측을 가를 조건을 찾아볼 수도 있다. 풀이가 막히면 서로 사용한 가정을 비교하거나 한 사람이 자기 실수를 발견하고 다른 사람이 다시 시작할 첫 식을 제안한다. 풀이를 마치면 상대가 맞힌 판단을 구체적으로 인정하고, 독립적인 검산을 해 보거나 다음 예제에서 같은 판단을 꺼내 쓴다. 이런 흐름을 소재·학습 단계·관계에 맞게 조합하거나, 해당 화자들이라면 자연스럽게 할 새 대화를 써 본다. 이어지는 응답은 직전 발언의 구체적인 관찰·질문·판단을 받아 새로운 근거·행동·반응을 보탠다. 익숙한 말버릇이나 짧은 농담은 상황과 관계에서 자연스럽게 나올 때 쓴다.
   - **분량과 배치.** 캐릭터를 쓰는 책의 기본 목표는 **최종 PDF 전체 쪽수 × 0.75를 반올림한 말풍선 수**다. 181쪽이면 약 136개다. 사용자가 정한 개수나 비율이 있으면 그 값을 따른다. `<avatar>`, 기존 `<miku>`, `<warn>`는 박스 하나마다 각각 한 개로 센다. 단원 도입, 풀이법을 고르는 지점, 풀이 중 자주 막히는 단계, 예제 마무리에 나누어 배치한다. 필요한 확인이 한 턴에 끝나면 단독 대사를 쓴다. 한 장면에서 이어지는 대사는 가능한 한 같은 쪽에 둔다.

## A. 원고 태그 참조

속성값은 큰따옴표로 감싼다. 원고의 목차 속성은 영어 제목 또는 병기용 `영어||한글`, 태그 목록은 `태그1|태그2`로 쓴다. 수식은 `$…$` 또는 `$$…$$`, 텍스트 속 `<`와 `&`는 HTML 엔티티로 적는다. 전체 예시는 추출한 `examples/10_sample.html`에 있다.

| 용도 | 마크업과 적용점 |
|---|---|
| 단원·목차 | `<divider no="01" title="…" kr="한국어 · 소주제" wk="Week 9" lab="Chapter"><li>…</li></divider>`. `lab`은 영어 구조에서 Chapter, Mixed Practice, Solutions를 쓴다. `<topic no="1-1" title="…" kr="…" toc="Title\|\|제목">…</topic>`. `page="flow"`는 앞 주제에 이어 배치하고 `toc=""`는 인쇄 목차 행만 생략한다. `ex`·`hint`는 근거가 있을 때 지정한다. |
| 제목·정의 | `<h3 class="s">Concept<span class="kr">개념</span></h3>`. `h3.s`는 세부 책갈피에 들어간다. `s pb`는 새 쪽 시작. `<div class="concept kwbox"><div class="kw"><div class="kt">Term<span class="ke">용어</span></div><div class="kd">정의</div></div></div>`. 본문 병기는 `span.ko`, 강조는 `b.k`(용어), `b.kp`(결론·함정), `b.kg`(힌트). |
| 적용·자료 | `div.formula`에 `span.cap`·수식·`div.note`, `div.laws`에 비교 카드 두 개. `ol.steps`·`ul.dot`, `table.grid`(가운데 정렬 `grid c`, 강조 `td.hl`), `figure.fig`에 이미지·`figcaption.cap` 또는 `div.fig`에 SVG·`div.cap`을 쓴다. |
| 화자 | `<avatar>대사</avatar>`(기존 `<miku>` 지원), `<warn>조건·힌트·검산법 등</warn>`. 빌드가 `bubble_call`·`warn_label`을 붙인다. 이름형 프리셋은 이름과 가운뎃점을 함께 볼드 네온으로 표시한다. 대사 안에서는 프리셋에 맞게 독자나 상대를 부른다. |
| 예시·기출·힌트 | `<ex lab="Example 14.5 · PDF p. 706" source_id="14.5"><qq>지문</qq><so>풀이</so></ex>`. 새 예시는 `source_id` 생략 가능. `<exam t1="★ Past Exam · Year and Number" t2="Title (3pt)"><eq>지문</eq><ea>풀이</ea></exam>`. 교수님 발언은 같은 구조의 `<hint>`에 출처와 함께 쓴다. |
| 연습문제 | `<phead chapter="01" wk="Chapter 01" big="Practice" kr="연습문제" toc="Practice\|\|연습문제">안내</phead>` 직후 첫 `<prob no="1" first="1">…</prob>`에만 `first`를 붙인다. 이후 `<prob no="2">…</prob>`. 필요시 `tags="★ Past Exam Variant\|HINT"`, `span.pts`로 원래 배점 표시. |
| 해설과 번호 | `<solhead chapter="01" wk="Chapter 01" big="Solutions" kr="해설" toc="Solutions\|\|해설"></solhead>` 뒤에 `<sol no="1"><p>근거 … <span class="fa">최종 답</span></p></sol>`. `phead`·`solhead`의 `chapter`와 `prob`·`sol`의 `no`를 맞춘다. 머리가 없으면 개별 태그에 `chapter`를 적거나 책 전체의 고유 번호를 쓴다. 단원 표지나 새 머리에서 번호 범위가 재설정된다. |

개념확인 예시. 아래 묶음이 `phead` 바로 뒤에 오면 `first="1"`을 쓴다. 해설은 책 뒤의 같은 `chapter`에 둔다.

```html
<prob no="Q1" first="1"><ol class="sub">
<li><s>(1)</s> What is the first valid index of a three-element C++ array?</li>
<li><s>(2)</s> Is index 3 valid for that array? Give a reason.</li>
</ol></prob>
```

```html
<sol no="Q1">
<p><s>(1)</s> 배열 인덱스는 0부터 시작하므로 첫 인덱스는 <span class="fa">0</span>이다.</p>
<p><s>(2)</s> 유효한 인덱스는 0, 1, 2이므로 <span class="fa">범위 밖</span>이다.</p>
</sol>
```

## B. 추출과 설치

새 작업은 이 파일이 있는 폴더에서 아래 명령을 실행한다. 마지막 두 인자는 템플릿과 과목 작업 경로다. Windows PowerShell과 Bash에서 같은 Python 명령을 쓴다(환경에 따라 `python3`). 기존 원고를 개정할 때는 검수한 작업 폴더를 사용한다.

```text
python -c "
import re, sys
from pathlib import Path
sys.stdout.reconfigure(encoding='utf-8')
src, dest = map(Path, sys.argv[1:])
md = src.read_text(encoding='utf-8-sig')
blocks = re.findall(r'^#### 📄 FILE: (\S+)\n+\x60{4}[a-z]*\n(.*?)\n\x60{4}[ \t]*$', md, re.M | re.S)
if len(blocks) != 8 or len({name for name, _ in blocks}) != 8:
    sys.exit('내장 파일 8개의 이름과 코드 펜스를 확인하세요.')
for name, body in blocks:
    target = dest / name
    target.parent.mkdir(parents=True, exist_ok=True)
    if target.exists():
        if target.read_text(encoding='utf-8-sig') != body + '\n':
            print('기존 파일 유지, 버전 확인:', target)
        continue
    with target.open('x', encoding='utf-8') as stream:
        stream.write(body + '\n')
for name in ('assets', 'content', 'out'):
    (dest / name).mkdir(exist_ok=True)
" prompt.md build/subject-final
```

- 요청한 프리셋은 실제 `preset/*/avatar.md`에서 찾아 작업 폴더의 `avartar.md`로 복사한다. 일반 얼굴·주의 얼굴·표지 이미지도 JSON `assets`가 가리키는 상대 경로에 복사한다. 프리셋 미지정 시 기존 작업의 선택을 이어 쓰고, 새 작업은 이미지가 갖춰진 프리셋 중 하나를 사용해 선택을 밝힌다. `config.json`의 표지·목차·꼬리말·보호 용어 등 샘플 값을 이번 과목에 맞춘다. `mode`는 내장 설정값(`lecture` 또는 `textbook`)이며 자료의 실제 역할은 1절에서 정한다. 새 예시는 영어 구조, `structure_language`가 없는 기존 설정은 병기를 유지한다. 엔진이 다르면 새 폴더에 추출한 후 기존 설정·이미지·원고·출처 목록을 가져온다.
- 같은 Python 환경에 `playwright pillow pikepdf`, Poppler 실행 파일 `pdftotext`·`pdftoppm`·`pdfinfo`, 3절의 글꼴을 설치하거나 `assets/`에 `Poppins-SemiBold.ttf`, `Poppins-Bold.ttf`, `Inter-Variable.ttf`, `NotoSansKR-VF.ttf`를 둔다. Python 패키지가 필요하면 `python -m pip install playwright pillow pikepdf`. 기존 Chromium은 `STUDY_NOTES_CHROMIUM`으로 경로를 지정하고, 설치가 필요하면 `python -m playwright install chromium`을 쓴다. KaTeX는 기존 배포본을 `.katex/node_modules/katex/dist/`에 두거나 npm을 통해 빌더가 설치한다.
- 새 환경에서는 과목별 출처 목록을 연결하기 전에 작업 폴더에서 `python engine/build.py out/sample.pdf --content examples`와 `python engine/check.py out/sample.pdf`로 설치를 확인한다. 실제 책은 `content/`만 읽는다.

## C. 빌드와 합격 기준

지정 연습문제가 있으면 `config.json`에 `"source_inventory": "source_items.json"`을 설정한다. 같은 폴더의 목록에 `{"selected_problems":{"04":["1","2"],"05":["1"]}}`처럼 원본 단원별 번호를 문자열로 적는다. 단원 구분 없는 고유 번호는 빈 키 `""`를 쓴다. 빌더는 각 지정 번호가 문제와 해설 양쪽에 있는지 확인한다. 추가 연습은 같은 단원에서 별도 번호를 쓴다. 원서 본문 예제의 전수 검사에는 같은 파일의 별도 키 `"problem_ids":["14.5","14.CT1"]`와 원고 `<ex source_id="…">`를 사용한다. 두 종류의 목록은 필요한 것만 둔다.

작업 폴더에서 `python engine/build.py --check-source`로 ID를 먼저 확인한다. 최종 조판은 `python engine/build.py out/정리본.pdf` → `python engine/check.py out/정리본.pdf` 순으로 검사한다. 해당 빌드의 `.pdf.html`을 PDF 옆에 둔다.

집필 중에는 원자료·원고 대조, ID 검사, 수치 검산을 먼저 끝내고 수정 사항을 모아 빌드한다. 같은 파일을 검수할 때는 해당 빌드의 PDF와 검수 시트를 재사용한다. SPARSE-PAGE는 추출 글자가 적은 쪽, BOTTOM-GAP은 렌더한 본문 영역의 하단 약 40% 이상이 비어 보이는 쪽을 가리킨다. 두 신호는 확대 검토할 후보이며, 배치의 적절성은 실제 면에서 판단한다. 아래 기준은 전달할 최종 PDF에 적용한다. 병합본은 구성 PDF별 자동 검사 후 완성 파일을 렌더해 대조한다.

| 점검 | 합격을 확인할 근거 |
|---|---|
| 범위와 설명 깊이 | 범위 자료의 실제 면을 다시 넘기며 2절 대응표에서 빠진 학습 항목도 찾는다. 보강 자료를 사용한 행은 그 자료에서 풀어 쓴 중간 판단이나 적용 조건과 최종 본문 쪽을 짝지어 확인한다. 번호 없는 계산은 중간식·수치, 도해는 비교할 두 대상과 판단을 대조한다. 지정 문항은 전수 대조한다. 절·예제 ID 개수로는 번호 없는 누락을 발견할 수 없다. |
| 본문만으로 푸는 시험 | 첫 판단이 다른 유형마다 대표 문항을 고른다. 가능하면 본문 예제와 조건·수치·그림이 다른 문항을 써서, 뒤쪽 해설을 가리고 앞선 본문만으로 푼다. `문제 ID → 첫 판단과 첫 식(또는 판정 기준) → 이를 가르친 본문 쪽 → 계산·판정 결과`를 남긴다. 해설에서 처음 등장하는 전제·공식·도해 해석이 필요했다면 해당 본문을 고치고 다시 푼다. |
| 정확도와 분량 | 수치 답은 원래 조건에서 Python 등으로 독립 검산하고 소문항별 답·단위·부호와 대조한다. 근사는 생략한 항의 크기를 확인한다. 코드·경우의 수는 필요한 경우 실행·완전 탐색으로 확인한다. 본문(개념·도해·유도·본문 예제), 문항·풀이 공간, 뒤쪽 해설, 표지·목차·구분 쪽의 분량을 구분한다. 설명 깊이는 지정 원자료의 논리와 최종 본문을 직접 비교해 판단한다. |
| 페이지와 서식 | `out/sheets/<PDF 이름>/`의 모든 검수 시트를 보고 의심 쪽은 확대한다. 빈 쪽·큰 하단 여백은 앞뒤 쪽에서 개쪽 사유와 다음 블록 크기를 확인한다. 단원 표지와 의도한 풀이 공간은 용도를 기록한다. 긴 예제의 단계, 그림·캡션·첫 참조 순서, 식·축·단위의 잘림, 문항 색과 풀이 줄을 확인한다. 표지·목차·본문·문제·해설과 두 말풍선에서 3절의 NEON·언어·얼굴·꼬리·이름·줄바꿈을 대조하고 확인 쪽을 남긴다. |
| 캐릭터 대사 | 최종 PDF의 전체 쪽수, 화자별 실제 말풍선 수와 합계, 쪽수 대비 비율을 기록하고 3절의 목표와 비교한다. 단원별로 학습 시작·막힌 지점·성취 확인을 돕는 대사를 읽고, 호칭·말투·반응이 프리셋에 맞는지와 다음 행동이 구체적인지 확인한다. 이어지는 대사는 앞말을 받아 새 관찰·판단·반응을 보태는지 확인한다. 인접 대화와 나란히 읽어 같은 화자가 매번 질문·정정을 맡는 흐름, 단절된 응답, 어긋난 캐릭터성, 장면과 무관한 농담이 있으면 다시 쓴다. 조판 때문에 응답이 앞말과 멀어지거나 말풍선이 참조 대상을 앞서면 배치를 조정하고 다시 렌더한다. |
| 이동과 텍스트 | 실제 목차 링크의 도착 쪽과 인쇄 쪽을 대조한다. 같은 쪽의 두 주제는 각 제목 위치, 세부 책갈피는 올바른 상위 주제와 도착 제목을 확인한다. 제목과 한글 본문의 고유 문구를 최종 PDF에서 검색·복사해 중복·깨짐을 확인하고 `쪽 · 시험한 문구 · 결과`를 남긴다. 병합·후처리가 있으면 완성 파일에서 링크·책갈피·쪽 번호·검색을 다시 확인한다. |

**수정과 전달.** 자동 오류와 각 검토 후보를 확인하고 해결한 내용 또는 의도한 배치의 근거를 기록한다. 누락·비약·오답·조판 결함을 발견하면 해당 원고를 고쳐 재빌드한다. 바뀐 쪽과 앞뒤, 뒤로 밀린 구간, 목차와 대응표의 쪽 번호를 갱신·재검수한다. 승인된 제작 범위에서는 이 과정을 스스로 반복한다. 필수 자료의 결손 등으로 끝내 확인할 수 없는 항목은 위치·영향과 함께 미확인으로 보고한다.

합격한 검색·복사 가능 PDF 한 개를 `output/pdf/`에 전달한다. 원고·대응표·검산 기록은 작업 폴더에 보관한다. 최종 응답에는 PDF 링크, 실제 범위·깊이, 내용 대조와 본문 단독 풀이의 대표 근거(쪽·판단·결과), 조판 검수 결과, 생략·미확인을 짧게 적는다.

## D. 내장 파일

8개 블록을 B의 명령으로 추출한다. `config.json`과 샘플의 계산논리 과목명·시험 발언은 서식 예시다.

#### 📄 FILE: config.json

````json
{
  "_설명": "과목과 요청에 맞는 항목을 바꾼다. 아래 예시는 계산논리 기말 정리본 설정.",
  "mode": "lecture",
  "question_language": "en",
  "structure_language": "en",
  "footer": "COMPUTATIONAL LOGIC",
  "cover": {
    "eyebrow": "FINAL STUDY NOTES",
    "title_lines": ["Computational", "Logic"],
    "sub_html": "계산논리 · <b>Week 9 – 15</b> 개념 정리 &amp; 기출 · 연습문제",
    "chips": ["Number Theory", "Induction", "Counting", "Recursion · Catalan", "Graph Theory", "P vs NP"]
  },
  "toc_lead_html": "Week 9 – 15 · 개념 → 공식 → 예시 → <b class=\"kp\">★ 기출</b> → 연습문제 순서로 정리했어요. <b class=\"kg\">HINT</b>는 교수님이 수업에서 시험을 언급한 부분이에요.",
  "keep_terms": ["공개키 암호", "유클리드 호제법"]
}
````

#### 📄 FILE: engine/style.css

````css
/* ====== 네온 학습지 개념서 디자인 ====== */
:root{
  --bg:#050708; --panel:#0b1214; --panel2:#0e181b;
  --text:#e6f2f1; --muted:#93aeab;
  --miku:#39c5bb; --neon:#5ef2e6; --deep:#1d6f69;
  --pink:#ff5aa5; --pinkSoft:#ff9cc8; --gold:#ffd166;
  --line:rgba(57,197,187,.38); --lineSoft:rgba(57,197,187,.18);
}
@page{
  size:A4; margin:24mm 22mm 25mm; background:var(--bg);
  @bottom-left{content:"__FOOTER__"; font:600 7.5pt Poppins, sans-serif; letter-spacing:.22em; color:#3c6f6b;}
  @bottom-right{content:counter(page); font:600 9pt Poppins, sans-serif; color:#39c5bb;}
}
@page cover{ margin:0; @bottom-left{content:none} @bottom-right{content:none} }
@page divider{ margin:0; @bottom-left{content:none} @bottom-right{content:none} }

*{box-sizing:border-box}
html{background:var(--bg); -webkit-print-color-adjust:exact; print-color-adjust:exact;}
body{margin:0; color:var(--text); font-family:Inter,"Noto Sans CJK KR",sans-serif; font-size:10.4pt; line-height:1.78; font-weight:400; word-break:keep-all; overflow-wrap:normal;}
p{margin:0 0 3.2mm; orphans:3; widows:3}
.katex{font-size:1.1em; color:#f2fbfa}
.katex .katex-mathml{display:none !important}
.katex-display{margin:2mm 0; overflow:hidden; padding:.5mm 0}
.heading-marker{display:inline-block; width:0; white-space:nowrap; font:3pt/0 Arial,sans-serif; letter-spacing:0; text-transform:none; text-shadow:none}

/* ---------- keywords ---------- */
b.k, .k{color:var(--neon); font-weight:800}
b.kp, .kp{color:var(--pink); font-weight:800}
b.kg{color:var(--gold); font-weight:800}
b{font-weight:700; color:#ffffff}

/* ---------- cover ---------- */
section.cover{page:cover; position:relative; width:210mm; height:297mm; overflow:hidden; background:#000; break-after:page}
.cover img.art{position:absolute; inset:0; width:100%; height:100%; object-fit:cover;}
.cover .shade{position:absolute; inset:0; background:linear-gradient(180deg, rgba(5,7,8,0) 0%, rgba(5,7,8,0) 34%, rgba(5,7,8,.08) 42%, rgba(5,7,8,.3) 50%, rgba(5,7,8,.62) 59%, rgba(5,7,8,.86) 68%, rgba(5,7,8,.97) 77%, #050708 86%);}
.cover .titlebox{position:absolute; left:16mm; right:16mm; bottom:24mm;}
.cover .eyebrow{font:600 9pt Poppins; letter-spacing:.42em; color:var(--pink); text-shadow:0 0 8px rgba(255,90,165,.65); margin-bottom:3mm}
.cover h1{margin:0; font-family:Poppins; font-weight:600; font-size:47pt; line-height:1.0; letter-spacing:-.01em; color:#eafffd;
  text-shadow:0 0 4px #5ef2e6, 0 0 14px rgba(57,197,187,.95), 0 0 34px rgba(57,197,187,.65), 0 0 60px rgba(57,197,187,.35);}
.cover h1 span{display:block}
.cover .rule{height:2px; width:62mm; margin:6mm 0 5mm; background:linear-gradient(90deg,var(--neon),rgba(94,242,230,0)); box-shadow:0 0 10px var(--miku)}
.cover .sub{font-size:11.5pt; color:#cfe9e6; letter-spacing:.02em}
.cover .sub b{color:var(--neon)}
.cover .meta{margin-top:7mm; display:flex; gap:3mm; flex-wrap:wrap}
.cover .chip{border:1px solid var(--line); color:#bfe6e2; border-radius:20px; padding:1mm 3.6mm; font:500 8pt Poppins,"Noto Sans CJK KR"; letter-spacing:.06em}
.cover .credit{position:absolute; right:16mm; bottom:10mm; font:500 6.8pt Poppins; color:#4f7774; letter-spacing:.08em}

/* ---------- contents ---------- */
section.toc{break-after:page; position:relative}
.toc h2.big{font:600 30pt Poppins; margin:0 0 2mm; color:#eafffd; text-shadow:0 0 12px rgba(57,197,187,.7)}
.toc .lead{color:var(--muted); margin-bottom:9mm; font-size:9.6pt}
.toc .wk{display:grid; grid-template-columns:22mm 1fr; gap:0 4mm; margin-bottom:7mm; break-inside:avoid}
.toc .wk .n{font:600 22pt Poppins; color:var(--miku); text-shadow:0 0 10px rgba(57,197,187,.6); line-height:1}
.toc .wk .n small{display:block; font:600 7pt Poppins,"Noto Sans CJK KR"; letter-spacing:.3em; color:#4f8f8a; margin-bottom:1mm}
.toc .wk .t{font-weight:700; font-size:11.5pt; color:#fff; margin-bottom:1.2mm}
.toc .wk .t .kr{font-weight:500; color:var(--muted); font-size:10pt}
.toc .wk ul{list-style:none; margin:0; padding:0}
.toc a{color:inherit; text-decoration:none}
.toc li a{display:flex; justify-content:space-between; gap:4mm; width:100%}
.toc .wk li{display:flex; justify-content:space-between; gap:4mm; color:#c5dedb; font-size:9.6pt; border-bottom:1px dotted rgba(57,197,187,.18); padding:.7mm 0}
.toc .wk li.ex{color:var(--pink); font-weight:700}
.toc .wk li.hn{color:var(--gold); font-weight:700}
.toc .wk li .tpg{font:600 9pt Poppins; color:var(--miku); min-width:8mm; text-align:right}

/* ---------- divider ---------- */
section.divider{page:divider; position:relative; width:210mm; height:297mm; overflow:hidden; background:var(--bg); break-before:page; break-after:page}
.divider .frame{position:absolute; inset:14mm; border:1px solid rgba(57,197,187,.22)}
.divider .frame::before{content:""; position:absolute; left:-1px; top:-1px; width:30mm; height:30mm; border-left:2px solid var(--neon); border-top:2px solid var(--neon)}
.divider .frame::after{content:""; position:absolute; right:-1px; bottom:-1px; width:30mm; height:30mm; border-right:2px solid var(--pink); border-bottom:2px solid var(--pink)}
.divider .inner{position:absolute; left:30mm; right:30mm; top:70mm}
.divider .label{font:600 10pt Poppins,"Noto Sans CJK KR"; letter-spacing:.5em; color:var(--pink); text-shadow:0 0 8px rgba(255,90,165,.6)}
.divider .num{font:600 120pt Poppins; line-height:.95; color:transparent; -webkit-text-stroke:1.6px var(--neon); text-shadow:0 0 18px rgba(57,197,187,.55); margin:2mm 0 6mm -2mm}
.divider .title{font:600 25pt Poppins,"Noto Sans CJK KR"; line-height:1.25; color:#f0fffe; text-shadow:0 0 10px rgba(57,197,187,.6)}
.divider .kor{font-size:12pt; color:var(--miku); margin-top:2mm; font-weight:700}
.divider .wkn{font:600 8pt Poppins,"Noto Sans CJK KR"; letter-spacing:.2em; color:#4f8f8a; margin-top:2mm}
.divider .bar{height:2px; width:50mm; margin:9mm 0 8mm; background:linear-gradient(90deg,var(--neon),transparent); box-shadow:0 0 8px var(--miku)}
.divider ol{margin:0; padding:0; list-style:none; counter-reset:t}
.divider ol li{counter-increment:t; font-size:11pt; color:#d2e8e6; margin:0 0 3.2mm; display:flex; gap:4mm; align-items:baseline}
.divider ol li::before{content:counter(t, decimal-leading-zero); font:600 9pt Poppins; color:var(--miku); min-width:8mm}
.divider ol li .ex, .divider ol li .hn{font:700 7.5pt Poppins,"Noto Sans CJK KR"; color:var(--pink); border:1px solid rgba(255,90,165,.7); border-radius:10px; padding:0 2.2mm; margin-left:2mm; letter-spacing:.04em; white-space:nowrap}
.divider ol li .hn{color:var(--gold); border-color:rgba(255,209,102,.7)}

/* ---------- topic headings ---------- */
section.topic{break-before:page; position:relative}
section.topic.flow{break-before:auto}
section.topic.flow h2.t{margin-top:6mm}
h2.t{margin:0 0 7mm; font-family:Poppins,"Noto Sans CJK KR"; font-weight:600; font-size:19pt; line-height:1.3; color:#f2fffe; text-shadow:0 0 10px rgba(57,197,187,.55); padding-bottom:3.4mm; border-bottom:1px solid var(--line); position:relative; break-after:avoid}
h2.t .no{display:block; font-size:8.5pt; letter-spacing:.34em; color:var(--miku); text-shadow:none; margin-bottom:1.5mm}
h2.t .kr{font-size:12pt; color:var(--miku); font-weight:700; text-shadow:none; margin-left:2mm}
h2.t::after{content:""; position:absolute; left:0; bottom:-1px; width:34mm; height:2px; background:var(--neon); box-shadow:0 0 8px var(--neon)}
h3.s{font-family:Poppins,"Noto Sans CJK KR"; font-weight:600; font-size:12.6pt; color:#eafffd; margin:9mm 0 3.5mm; display:flex; align-items:center; gap:2.5mm; break-after:avoid}
h3.s{position:relative}
h3.s::before{content:""; width:2.2mm; height:2.2mm; background:var(--neon); transform:rotate(45deg); box-shadow:0 0 7px var(--neon); flex:none}
h3.s .kr{font-size:10.5pt; color:var(--miku); font-weight:700}
h2.t + .keep h3.s, h2.t + h3.s{margin-top:2mm}
.tag{display:inline-block; font:700 7.6pt Poppins,"Noto Sans CJK KR"; color:var(--pink); border:1px solid var(--pink); border-radius:10px; padding:0 2.4mm; margin-left:2mm; letter-spacing:.05em; text-shadow:0 0 6px rgba(255,90,165,.6); box-shadow:0 0 6px rgba(255,90,165,.35); vertical-align:middle; line-height:1.6}
.tag.h{color:var(--gold); border-color:var(--gold); text-shadow:0 0 6px rgba(255,209,102,.5); box-shadow:0 0 6px rgba(255,209,102,.3)}

/* ---------- concept / formula ---------- */
.concept{border-left:2px solid var(--miku); padding:1mm 0 1mm 5mm; margin:0 0 6mm; break-inside:avoid}
.concept p:last-child{margin-bottom:0}
.example .lab, .formula .cap{font:600 7.4pt Poppins,"Noto Sans CJK KR"; letter-spacing:.32em; color:var(--miku); margin-bottom:1.4mm; display:block; text-align:left}
.formula{background:var(--panel); border:1px solid var(--lineSoft); border-radius:3mm; padding:4mm 6mm; margin:0 0 6mm; break-inside:avoid; box-shadow:inset 0 0 18px rgba(57,197,187,.05); text-align:center}
.formula .note{text-align:center; color:var(--muted); font-size:9pt; margin-top:1mm}
.formula p:last-child{margin-bottom:0}
.laws{display:grid; grid-template-columns:1fr 1fr; gap:3.5mm 5mm; margin:0 0 6mm}
.laws > div{background:var(--panel); border:1px solid var(--lineSoft); border-radius:2.5mm; padding:2.6mm 4mm; break-inside:avoid; font-size:10pt}
.laws > div .h{display:block; font:600 9.6pt Poppins,"Noto Sans CJK KR"; color:var(--neon); margin-bottom:1mm}

/* keyword rows inside concept */
.concept.kwbox{padding:0 0 0 5mm; display:grid; grid-template-columns:minmax(30mm,max-content) minmax(0,1fr); column-gap:4.5mm}
.kw{display:grid; grid-column:1/-1; grid-template-columns:subgrid; column-gap:4.5mm; padding:2mm 0; border-bottom:1px dotted rgba(57,197,187,.18); break-inside:avoid}
.kw:last-child{border-bottom:none}
.kt{font:600 10.4pt Poppins,"Noto Sans CJK KR"; color:var(--neon); line-height:1.5; white-space:nowrap}
.kt .ke{display:block; font:500 7.6pt Poppins,"Noto Sans CJK KR"; color:var(--muted); letter-spacing:.02em; margin-top:.4mm}
.kd{line-height:1.72}

/* ---------- example ---------- */
.example{border:1px solid var(--line); border-radius:3mm; padding:4.5mm 5.5mm; margin:0 0 7mm; break-inside:avoid; background:linear-gradient(180deg,rgba(57,197,187,.05),rgba(57,197,187,0) 40%)}
.example .lab{color:var(--neon)}
.example .q{font-weight:600; color:#fff; margin-bottom:2.5mm}
.sol{border-top:1px dashed rgba(57,197,187,.3); padding-top:2.8mm; margin-top:1mm}
.sol::before{content:"풀이"; display:table; font:700 8pt "Noto Sans CJK KR"; color:#061012; background:var(--miku); border-radius:1.2mm; padding:0 2mm; margin-bottom:1.5mm}
ol.steps{margin:0; padding-left:0; list-style:none; counter-reset:st}
ol.steps > li{counter-increment:st; position:relative; padding:1mm 0 1mm 7mm; border-bottom:1px dotted rgba(57,197,187,.14)}
ol.steps > li::before{content:counter(st); position:absolute; left:0; top:1mm; font:600 9pt Poppins; color:var(--miku)}
ul.dot{margin:0 0 3mm; padding-left:5mm}
ul.dot li{margin:.8mm 0}
ul.dot li::marker{color:var(--miku)}
code{font-family:"DejaVu Sans Mono",monospace; font-size:.92em; color:#dff7f4}

/* ---------- Character bubble ---------- */
.miku{display:flex; align-items:flex-start; gap:4mm; margin:0 0 4mm; break-inside:avoid; padding-top:3mm}
.miku img{width:15mm; height:15mm; border-radius:50%; border:1.6px solid var(--neon); box-shadow:0 0 10px rgba(57,197,187,.7); flex:none; object-fit:cover}
.miku .bub{position:relative; flex:1; background:#0c1a1c; border:1px solid var(--miku); border-radius:4mm; padding:3mm 4.6mm; color:#e9fbf9; box-shadow:inset 0 0 14px rgba(57,197,187,.10); margin-top:1.5mm}
.miku .bub::before{content:""; position:absolute; left:-2.3mm; top:4mm; width:4mm; height:4mm; background:#0c1a1c; border-left:1px solid var(--miku); border-bottom:1px solid var(--miku); transform:rotate(45deg)}
.miku .call{color:var(--neon); font-weight:800; text-shadow:0 0 6px rgba(57,197,187,.5)}

/* ---------- warning bubble ---------- */
.wrapw{break-inside:avoid; padding:1mm 0 5mm 6mm}
.warn{position:relative; margin:0; padding:3.2mm 5mm; border:1.4px solid var(--pink); border-radius:4mm; background:#1a0b13; box-shadow:inset 0 0 14px rgba(255,90,165,.10)}
.warn::before{content:""; position:absolute; left:-2.5mm; top:5mm; width:4.2mm; height:4.2mm; background:#1a0b13; border-left:1.4px solid var(--pink); border-bottom:1.4px solid var(--pink); transform:rotate(45deg)}
.warn .wl{font:800 10.5pt "Noto Sans CJK KR"; color:var(--pink); text-shadow:0 0 8px rgba(255,90,165,.6)}

/* ---------- exam / hint ---------- */
.exam{border:1.5px solid var(--pink); border-radius:3.5mm; padding:0; margin:2mm 0 8mm; box-shadow:inset 0 0 24px rgba(255,90,165,.10); overflow:hidden; break-inside:avoid}
.exam .hd{display:flex; justify-content:space-between; align-items:center; gap:4mm; padding:2.4mm 5mm; background:linear-gradient(90deg,rgba(255,90,165,.22),rgba(255,90,165,.02)); border-bottom:1px solid rgba(255,90,165,.45)}
.exam .hd .t1{font:700 10pt Poppins,"Noto Sans CJK KR"; color:#ffd2e6; letter-spacing:.03em}
.exam .hd .t2{font:600 7.8pt Poppins,"Noto Sans CJK KR"; letter-spacing:.14em; color:var(--pink); text-align:right}
.exam .bd{padding:4.5mm 5.5mm 4mm}
.exam .qq{font-weight:600; color:#fff; margin-bottom:3mm}
.exam .ans{border-top:1px dashed rgba(255,90,165,.4); padding-top:2.8mm; margin-top:1mm}
.exam .ans::before{content:"풀이"; display:table; font:700 8pt "Noto Sans CJK KR"; color:#1a0710; background:var(--pink); border-radius:1.2mm; padding:0 2mm; margin-bottom:1.5mm}
.exam.hint{border-color:var(--gold); box-shadow:inset 0 0 24px rgba(255,209,102,.08)}
.exam.hint .hd{background:linear-gradient(90deg,rgba(255,209,102,.2),rgba(255,209,102,.02)); border-bottom-color:rgba(255,209,102,.45)}
.exam.hint .hd .t1{color:#fff1cc} .exam.hint .hd .t2{color:var(--gold)}
.exam.hint .ans{border-top-color:rgba(255,209,102,.4)}
.exam.hint .ans::before{background:var(--gold); color:#1a1405}

/* ---------- tables ---------- */
table.grid{border-collapse:collapse; width:100%; margin:1mm 0 4mm; font-size:9.6pt; break-inside:avoid}
table.grid th{color:var(--neon); text-align:left; font-weight:700; border-bottom:1.4px solid var(--miku); padding:1.4mm 3mm; white-space:nowrap}
table.grid td{padding:1.4mm 3mm; border-bottom:1px solid rgba(57,197,187,.12); vertical-align:top}
table.grid.c td, table.grid.c th{text-align:center}
table.grid td.hl{color:var(--pinkSoft); font-weight:800}
.fig{text-align:center; margin:1mm 0 5mm; break-inside:avoid}
.fig svg{max-width:100%; height:auto}
.fig img{display:block; margin:auto; max-width:100%; max-height:65mm; height:auto; width:auto}
.fig .cap{font-size:9pt; color:var(--muted); margin-top:1mm}

/* ---------- practice (one problem per page) ---------- */
.practice-head{display:flex; flex-wrap:wrap; align-items:flex-end; justify-content:space-between; border-bottom:1px solid var(--line); padding-bottom:3mm; margin-bottom:5mm; position:relative}
.practice-head .big{font:600 22pt Poppins,"Noto Sans CJK KR"; color:#f2fffe; text-shadow:0 0 10px rgba(57,197,187,.6); order:1}
.practice-head .kr{font:700 13pt "Noto Sans CJK KR"; color:var(--miku); margin-left:2mm; order:2; margin-right:auto; align-self:flex-end; padding-bottom:1.2mm}
.practice-head .wk{font:600 8pt Poppins,"Noto Sans CJK KR"; letter-spacing:.3em; color:var(--pink); order:3; padding-bottom:1.6mm}
.practice-head .desc{order:4; flex-basis:100%; font-size:9.6pt; color:var(--muted); margin-top:3mm}
.solhead{break-before:page}
.pg{height:247mm; display:flex; flex-direction:column; break-before:page; overflow:hidden; position:relative}
.pq{display:grid; grid-template-columns:13mm 1fr; gap:3mm; margin:0 0 5mm; flex:none}
.pq .n{font:600 13pt Poppins; color:var(--neon); text-shadow:0 0 8px rgba(57,197,187,.6); line-height:1.5}
.pq .tags{margin-bottom:1.5mm}
.tp{display:inline-block; font:600 7.6pt Poppins,"Noto Sans CJK KR"; color:var(--miku); letter-spacing:.06em; border:1px solid var(--lineSoft); border-radius:1.4mm; padding:0 1.8mm; margin-right:1.5mm}
.tp.x{color:var(--pink); border-color:rgba(255,90,165,.5)}
.tp.h{color:var(--gold); border-color:rgba(255,209,102,.5)}
.pq ol.sub{list-style:none; margin:2mm 0 0; padding:0}
.pq ol.sub li{padding:.6mm 0 .6mm 8mm; position:relative}
.pq ol.sub li .ss{position:absolute; left:0}
.ss{color:var(--neon); font-weight:800; margin-right:1mm}
.pts{font:600 8.4pt Poppins; color:var(--muted)}
.work{flex:1; min-height:60mm; border:1px dashed rgba(57,197,187,.28); border-radius:3mm; position:relative}
.work-rules{position:absolute; inset:0; padding-top:9mm; border-radius:inherit; overflow:hidden}
.work-rules>div{height:35px; border-top:1px solid #0a1818}
.work::before{content:"풀이 공간"; position:absolute; top:-2.6mm; left:4mm; background:var(--bg); padding:0 2mm; font:600 7.6pt "Noto Sans CJK KR"; color:var(--miku); letter-spacing:.1em}

/* ---------- solutions ---------- */
.ps{display:grid; grid-template-columns:13mm 1fr; gap:3mm; margin:0 0 7mm; padding-bottom:5mm; border-bottom:1px dashed rgba(57,197,187,.22); break-inside:avoid}
.ps .n{font:600 13pt Poppins; color:var(--neon); text-shadow:0 0 8px rgba(57,197,187,.6); line-height:1.4}
.ps .c p:last-child{margin-bottom:0}
.fa{display:inline-block; margin:0 .5mm; color:var(--neon); font-weight:800; border:1.4px solid var(--neon); border-radius:2mm; padding:0 2.6mm; background:rgba(57,197,187,.08)}

/* ---------- line-break control ---------- */
.nb{white-space:nowrap}
.ck{display:inline-block; max-width:100%; text-wrap:pretty}
.ck.flow{display:inline}
p, li, td, .q, .sol, .ans, .qq, .bub, .warn, .kd{text-wrap:pretty}
.keep{break-inside:avoid}
.keep:has(> h3.pb){break-before:page}

/* ---------- never split a block across pages ---------- */
.concept, .formula, .example, .miku, .exam, .laws, table, tr, p, ul, ol, .katex-display, .keep, .wrapw, .fig, .ps, .kw{break-inside:avoid; page-break-inside:avoid}
.ko{font-size:.8em; font-weight:500; color:var(--muted); margin-left:1mm}
b.k + .ko, b.kp + .ko{color:#7fb5b0}
.divider ol li .ko{font-size:.82em; margin-left:2mm}
.toc .wk li .tko{font-size:.86em; color:#6f9894; margin-left:2mm}
.divider ol li{display:block; position:relative; padding-left:12mm}
.divider ol li::before{position:absolute; left:0; top:.4mm}
.formula .cap, .example .lab{text-transform:uppercase}
/* warning bubble: face on the right, tail pointing right */
.wrapw{display:flex; align-items:flex-start; gap:4mm; padding:3mm 0 5mm 0}
.wrapw .warn{flex:1; margin-top:1.5mm}
.wrapw .warn::before{left:auto; right:-2.5mm; top:4mm; border-left:none; border-bottom:none; border-right:1.4px solid var(--pink); border-top:1.4px solid var(--pink)}
.wrapw img.wav{width:15mm; height:15mm; border-radius:50%; border:1.6px solid var(--pink); box-shadow:0 0 10px rgba(255,90,165,.6); flex:none; object-fit:cover}

body[data-structure="en"] :is(.divider .kor,.divider li .ko,.toc .kr,.toc .tko,h2.t .kr,h3.s .kr,.practice-head .kr){display:none}
body[data-structure="en"] :is(.sol,.exam .ans)::before{content:"Solution"}
body[data-structure="en"] .work::before{content:"Work Area"}

@media print{
  /* 인쇄 경계에서 테두리와 회전 장식이 잘리지 않도록 본문을 안쪽에 배치한다. */
  body{--print-inset:.8mm; padding-inline:var(--print-inset)}
  section:is(.cover,.divider){margin-inline:calc(-1 * var(--print-inset))}
  *, *::before, *::after{box-shadow:none !important}
}
````

#### 📄 FILE: engine/textfix.py

````python
"""Line-break control: keep parentheses, arrow steps, bold terms and short phrases on one line.
Long parentheticals / long arrow steps are moved to a new line."""
import re

BLOCK_TAGS = {'div', 'p', 'li', 'td', 'th', 'tr', 'table', 'thead', 'tbody', 'ol', 'ul', 'h1', 'h2', 'h3', 'section', 'br', 'img'}
ATOM_TAGS = {'svg', 'code', 'script', 'style'}
LABEL_CLASSES = {'ko', 'tko', 'tag', 'ke', 't1', 't2', 'wk', 'big', 'kr', 'lab', 'cap', 'h', 'call', 'wl', 'sl', 'pn', 'tp', 'tag-ex', 'tag-hint', 'ex', 'hn', 'no', 'pts', 'mk', 'fa', 'ss'}
INLINE_OK = {'b', 'span', 'i', 'em', 'strong', 'sub', 'sup', 'a', 'u'}
ARROWS = set('→⇒↔⇔')
DETERMINERS = {'그런', '이런', '저런', '같은', '작은', '큰', '다른', '모든', '각', '어떤', '어느', '새', '두', '세', '네', '한', '첫', '이', '그', '저', '가장', '아무', '있는', '없는', '바로', '더', '덜', '몇', '여러', '매'}


def prevword(ts, k):
    w = ''
    p = k - 1
    while p >= 0 and ts[p][0] == 'ch' and ts[p][1] not in ' \n' and not ts[p][1].startswith('&'):
        w = ts[p][1] + w
        p -= 1
    if p >= 0 and not (ts[p][0] == 'ch'):
        return ''
    return w


ENDINGS = ('고', '며', '면', '서', '는데', '니까', '므로', '어서', '해서', '라서', '이라', '인데', '하면', '되면', '으면', '려면')

LIMITS = {'default': dict(P=19, A=19, B=21, C=17, LINE=38),
          'td': dict(P=10, A=10, B=9, C=0, LINE=14),
          'th': dict(P=0, A=0, B=0, C=0, LINE=99),
          'h': dict(P=0, A=0, B=0, C=0, LINE=999)}


def vis_text(s):
    v = 0.0
    for ch in s:
        if '가' <= ch <= '힣' or ch in '①②③④⑤⑥⑦⑧⑨':
            v += 1.0
        elif ch == ' ':
            v += 0.3
        else:
            v += 0.55
    return v


def vis_math(tex):
    t = re.sub(r'\\(left|right|displaystyle|,|;|!|quad|qquad)', '', tex)
    t = re.sub(r'\\[a-zA-Z]+', 'x', t)
    t = re.sub(r'[{}^_]', '', t)
    return len(t) * 0.55


def tokenize(s):
    toks = []
    i, n = 0, len(s)
    while i < n:
        c = s[i]
        if c == '<':
            j = s.index('>', i) + 1
            tag = s[i:j]
            m = re.match(r'<(/?)([a-zA-Z0-9]+)', tag)
            name = m.group(2).lower() if m else ''
            closing = bool(m and m.group(1))
            if name in ATOM_TAGS and not closing:
                end = s.index(f'</{name}>', j) + len(name) + 3
                inner = re.sub(r'<[^>]+>', '', s[j:end])
                toks.append(('atom', s[i:end], vis_text(inner) if name == 'code' else 0))
                i = end
                continue
            if name == 'span' and not closing:
                cm = re.search(r'class="([^"]*)"', tag)
                cls = set(cm.group(1).split()) if cm else set()
                if cls & LABEL_CLASSES:
                    depth, k = 1, j
                    while depth:
                        o = s.find('<span', k); cl = s.find('</span>', k)
                        if o != -1 and o < cl:
                            depth += 1; k = o + 5
                        else:
                            depth -= 1; k = cl + 7
                    inner = re.sub(r'<[^>]+>', '', s[j:k])
                    toks.append(('atom', s[i:k], vis_text(inner)))
                    i = k
                    continue
            if name in BLOCK_TAGS:
                toks.append(('block', tag, name, closing))
            elif name in INLINE_OK:
                toks.append(('close' if closing else 'open', tag, name))
            else:
                toks.append(('block', tag, name, closing))
            i = j
        elif s.startswith('$$', i):
            j = s.index('$$', i + 2) + 2
            toks.append(('block', s[i:j], 'math', False))
            i = j
        elif c == '$':
            j = s.index('$', i + 1) + 1
            toks.append(('atom', s[i:j], vis_math(s[i + 1:j - 1])))
            i = j
        elif c == '&':
            m = re.match(r'&#?[a-zA-Z0-9]+;', s[i:])
            if m:
                toks.append(('ch', m.group(0)))
                i += len(m.group(0))
            else:
                toks.append(('ch', c)); i += 1
        else:
            toks.append(('ch', c)); i += 1
    return toks


def tvis(t):
    if t[0] == 'ch':
        return vis_text(t[1]) if not t[1].startswith('&') else 0.6
    if t[0] == 'atom':
        return t[2]
    return 0


def html(ts):
    return ''.join(t[1] for t in ts)


def balanced(ts):
    st = []
    for t in ts:
        if t[0] == 'open':
            st.append(t[2])
        elif t[0] == 'close':
            if not st or st[-1] != t[2]:
                return False
            st.pop()
    return not st


def vis(ts):
    return sum(tvis(t) for t in ts)


def wrap(ts, cls='nb'):
    return ('atom', f'<span class="{cls}">' + html(ts) + '</span>', vis(ts))


def is_ch(t, chars):
    return t[0] == 'ch' and t[1] in chars


def process_run(ts, ctx):
    L = LIMITS.get(ctx, LIMITS['default'])
    total = vis(ts)
    if L['P'] == 0 and L['B'] == 0:
        return ts
    # -2. every new sentence starts on a new line ("…해요. 유효 조건: …" → line break after the period)
    if ctx not in ('th', 'h', 'bubble', 'english'):
        k = 1
        while k < len(ts) - 1:
            if is_ch(ts[k], ' '):
                p = k - 1
                while p > 0 and ts[p][0] == 'ch' and ts[p][1] in '")”\'':
                    p -= 1
                prev = ts[p]
                end = prev[0] == 'ch' and prev[1] in '.!?'
                if end and prev[1] == '.' and p > 0 and ts[p - 1][0] == 'ch' and (ts[p - 1][1].isdigit() or ts[p - 1][1] in '.'):
                    end = False  # "3.", "…"
                if end and prev[1] == '.' and p > 1 and ts[p - 1][0] == 'ch' and ts[p - 1][1].isascii() and ts[p - 1][1].isalpha() and ts[p - 2][0] == 'ch' and not ts[p - 2][1].isalpha():
                    end = False  # "p.", "e."
                if end and prev[1] == '.':
                    prefix = html(ts[max(0, p - 4):p + 1])
                    if re.search(r'\b(?:vs|pp|e\.g|i\.e)\.$', prefix, re.IGNORECASE):
                        end = False
                nxt = ts[k + 1]
                if end and not (nxt[0] == 'ch' and nxt[1] in ' )(') and not (nxt[0] == 'atom' and ('class="pts"' in nxt[1] or 'class="fa"' in nxt[1])):
                    ts[k] = ('atom', '<br class="sbr">', 0)
            k += 1
        total = vis(ts)
    # -1. non-breaking spaces: short English terms ("Euler path") and "number + Korean word" ("21 통을")
    def isasc(t):
        return t[0] == 'ch' and len(t[1]) == 1 and (t[1].isascii() and (t[1].isalpha() or t[1] in "-'"))
    if ctx != 'english':
        for k in range(1, len(ts) - 1):
            if not is_ch(ts[k], ' '):
                continue
            a, b = ts[k - 1], ts[k + 1]
            if isasc(a) and isasc(b):
                l = k - 1
                while l > 0 and (isasc(ts[l - 1]) or is_ch(ts[l - 1], ' ')):
                    l -= 1
                r = k + 1
                while r < len(ts) - 1 and (isasc(ts[r + 1]) or is_ch(ts[r + 1], ' ')):
                    r += 1
                if r - l + 1 <= 24:
                    ts[k] = ('ch', '&nbsp;')
            elif a[0] == 'ch' and b[0] == 'ch' and '\uac00' <= b[1] <= '\ud7a3' and prevword(ts, k) in DETERMINERS:
                ts[k] = ('ch', '&nbsp;')
            elif a[0] == 'ch' and a[1].isdigit() and b[0] == 'ch' and '\uac00' <= b[1] <= '\ud7a3':
                ts[k] = ('ch', '&nbsp;')
    # 0. glue inline math to the particle / punctuation attached to it ("$x$를", "$n$.")
    i = 0
    while i < len(ts):
        t = ts[i]
        if t[0] == 'atom' and t[1].startswith('$'):
            k = i + 1
            while k < len(ts) and k - i <= 6 and ts[k][0] == 'ch' and ts[k][1] not in ' ()\n' and ts[k][1] not in ARROWS:
                k += 1
            s0 = i
            while s0 > 0 and i - s0 < 3 and ts[s0 - 1][0] == 'ch' and ts[s0 - 1][1] not in ' ()\n' and ts[s0 - 1][1] not in ARROWS:
                s0 -= 1
            if k - s0 > 1:
                ts[s0:k] = [('atom', html(ts[s0:k]) if False else '<span class="nb">' + html(ts[s0:k]) + '</span>', vis(ts[s0:k]))]
                i = s0 + 1
                continue
        i += 1
    # 0b. short inline formulas never break inside
    for k, t in enumerate(ts):
        if t[0] == 'atom' and t[1].startswith('$') and t[2] <= 16:
            ts[k] = ('atom', '<span class="nb">' + t[1] + '</span>', t[2])
    if ctx == 'english':
        return ts
    # 0c. short table cells / short runs stay on one line
    if ctx == 'td' and total <= 12 and balanced(ts) and not any(t[0] == 'atom' and '<br' in t[1] for t in ts):
        return [wrap(ts)]
    # 1. parentheses
    i = 0
    while i < len(ts):
        if is_ch(ts[i], '('):
            depth, j = 0, i
            while j < len(ts):
                if is_ch(ts[j], '('):
                    depth += 1
                elif is_ch(ts[j], ')'):
                    depth -= 1
                    if depth == 0:
                        break
                j += 1
            if j < len(ts) and balanced(ts[i:j + 1]):
                seg = ts[i:j + 1]
                v = vis(seg)
                # include an attached Korean particle right after ")" (e.g. "(x)는")
                k = j + 1
                while k < len(ts) and ts[k][0] == 'ch' and '가' <= ts[k][1] <= '힣':
                    k += 1
                seg2 = ts[i:k]
                # include the word right before "(" when glued (e.g. "C(15,6)", "gcd(a,b)")
                s0 = i
                while s0 > 0 and ts[s0 - 1][0] == 'ch' and ts[s0 - 1][1] not in ' \n' and not ts[s0 - 1][1].startswith('&'):
                    s0 -= 1
                if i - s0 > 6:
                    s0 = i
                seg3 = ts[s0:k]
                if v <= L['P'] and balanced(seg3):
                    ts[s0:k] = [wrap(seg3)]
                    i = s0 + 1
                    continue
                if v > L['P'] and total > L['LINE'] and i > 0:
                    ts[i:k] = [('atom', '<br class="pbr"><span class="plong">' + html(seg2) + '</span>', v)]
                    i += 1
                    continue
        i += 1
    # 1b. short quotations stay together
    qi = [k for k, t in enumerate(ts) if t[0] == 'ch' and t[1] in '"“”']
    for a, b in reversed(list(zip(qi[0::2], qi[1::2]))):
        seg = ts[a:b + 1]
        if balanced(seg) and vis(seg) <= L['P']:
            k = b + 1
            while k < len(ts) and ts[k][0] == 'ch' and '\uac00' <= ts[k][1] <= '\ud7a3':
                k += 1
            ts[a:k] = [wrap(ts[a:k])]
    # 2. arrows: keep "→ next step" together, or move a long step to a new line
    idx = [k for k, t in enumerate(ts) if t[0] == 'ch' and t[1] in ARROWS]
    for a in reversed(idx):
        if a >= len(ts) or not (ts[a][0] == 'ch' and ts[a][1] in ARROWS):
            continue
        e = a + 1
        while e < len(ts) and not (ts[e][0] == 'ch' and ts[e][1] in ARROWS) and not (is_ch(ts[e], '.') and (e + 1 == len(ts) or is_ch(ts[e + 1], ' '))):
            e += 1
        if e < len(ts) and is_ch(ts[e], '.'):
            e += 1
        seg = ts[a:e]
        # trailing spaces stay outside
        while seg and is_ch(seg[-1], ' '):
            seg = seg[:-1]
        e = a + len(seg)
        if not seg or not balanced(seg):
            continue
        v = vis(seg)
        if v <= L['A']:
            ts[a:e] = [wrap(seg)]
        elif total > L['LINE']:
            ts[a:a] = [('atom', '<br class="abr">', 0)]
    # 3. bold terms
    i = 0
    while i < len(ts):
        if ts[i][0] == 'open' and ts[i][2] == 'b':
            j = i + 1; depth = 1
            while j < len(ts):
                if ts[j][0] == 'open' and ts[j][2] == 'b':
                    depth += 1
                if ts[j][0] == 'close' and ts[j][2] == 'b':
                    depth -= 1
                    if depth == 0:
                        break
                j += 1
            if j < len(ts) and balanced(ts[i:j + 1]) and vis(ts[i:j + 1]) <= L['B']:
                ts[i:j + 1] = [wrap(ts[i:j + 1])]
            elif j < len(ts) and balanced(ts[i:j + 1]):
                # long bold phrase: keep each term-sized piece (split at ', ' / ' (' / ' · ') on one line
                inner = ts[i + 1:j]
                pieces, cur = [], []
                for k2, t2 in enumerate(inner):
                    cur.append(t2)
                    nxt = inner[k2 + 1] if k2 + 1 < len(inner) else None
                    if is_ch(t2, ' ') and nxt is not None and (is_ch(nxt, '(') or (k2 > 0 and is_ch(inner[k2 - 1], ',')) or is_ch(nxt, '·')):
                        pieces.append(cur); cur = []
                if cur: pieces.append(cur)
                if len(pieces) > 1:
                    newin = []
                    for pc in pieces:
                        core = list(pc); tail = []
                        while core and is_ch(core[-1], ' '):
                            tail.insert(0, core.pop())
                        if core and balanced(core) and vis(core) <= L['B']:
                            newin.append(wrap(core)); newin.extend(tail)
                        else:
                            newin.extend(pc)
                    ts[i + 1:j] = newin
        i += 1
    # 4. clause units (구·절 단위): text between commas / colons / connective endings becomes one
    #    inline-block unit, so a line can only break at a clause boundary (Budou-style chunking).
    if ctx not in ('h', 'th', 'bubble') and total > 12:
        out, cur = [], []

        def flush():
            core = list(cur)
            lead, tail = [], []
            while core and is_ch(core[0], ' '):
                lead.append(core.pop(0))
            while core and is_ch(core[-1], ' '):
                tail.insert(0, core.pop())
            if len(core) > 1 and balanced(core) and vis(core) > 3:
                out.extend(lead); out.append(('atom', '<span class="ck">' + html(core) + '</span>', vis(core))); out.extend(tail)
            else:
                out.extend(cur)
            cur.clear()

        for k, t in enumerate(ts):
            if t[0] == 'atom' and '<br' in t[1]:
                flush(); out.append(t); continue
            cur.append(t)
            if is_ch(t, ' ') and k > 0:
                prevtxt = re.sub(r'<[^>]+>', '', html(ts[max(0, k - 4):k])).rstrip()
                if prevtxt.endswith((',', ':', ';', ')')) or prevtxt.endswith(ENDINGS):
                    flush()
        flush()
        ts = out
    return ts


KTERMS = ['확장 유클리드 알고리즘', '유클리드 호제법', '유클리드 알고리즘', '확장 유클리드', '베주 항등식', '정렬 원리', '무한 강하', '강한 귀납법',
          '수학적 귀납법', '귀납 가정', '기저 단계', '귀납 단계', '생일 역설', '도박사의 오류', '포함배제의 원리', '전단사 법칙', '나눗셈 법칙',
          '곱의 법칙', '합의 법칙', '카탈란 수', '반사 원리', '악수 정리', '연결 성분', '다항 시간', '지수 시간', '결정 문제', '탐색 문제',
          '역순 쌍', '초기 조건', '점화 관계', '적정 채색', '공개키 암호', '파스칼 공식', '파스칼 삼각형', '가장 작은 양수', '가장 큰 정수',
          '일반해', '불변량 기법', '해밀턴 경로', '해밀턴 회로', '오일러 경로', '오일러 회로', '오일러 정리', '인접 행렬', '연결 그래프',
          '완전그래프', '바퀴 그래프', '부분집합의 합', '최악의 경우', '15-퍼즐', '4색 정리', '밀레니엄 문제', '영화표 거스름돈', '이웃하지 않는 책']


EXTRA_TERMS = []


def protect_terms(body):
    parts = re.split(r'(?s)(<[^>]+>|\$\$.*?\$\$|\$[^$]*\$)', body)
    for i, p in enumerate(parts):
        if p.startswith('<') or p.startswith('$'):
            continue
        for t in sorted(set(KTERMS + EXTRA_TERMS), key=len, reverse=True):
            if ' ' in t and t in p:
                p = p.replace(t, t.replace(' ', '&nbsp;'))
        parts[i] = p
    return ''.join(parts)


def fix(body):
    body = protect_terms(body)
    toks = tokenize(body)
    out = []
    stack = []
    run = []

    def ctx():
        for name in reversed(stack):
            if name in ('bubble', 'english'):
                return name
            if name in ('h2', 'h3'):
                return 'h'
            if name == 'th':
                return 'th'
            if name == 'td':
                return 'td'
        return 'default'

    def flush():
        nonlocal run
        if run:
            out.extend(process_run(run, ctx()))
            run = []

    for t in toks:
        if t[0] == 'block':
            flush()
            out.append(t)
            name, closing = t[2], t[3]
            if name in ('br', 'img', 'math') or t[1].endswith('/>'):
                continue
            if closing:
                if stack:
                    stack.pop()
            else:
                cm = re.search(r'class="([^"]*)"', t[1])
                cls = set(cm.group(1).split()) if cm else set()
                if cls & {'bub', 'warn'}:
                    stack.append('bubble')
                elif re.search(r'\blang="en(?:-[a-z0-9]+)*"', t[1], flags=re.I):
                    stack.append('english')
                elif cls & {'hd', 'pt', 'practice-head', 'solhead', 'kt'}:
                    stack.append('h3')
                else:
                    stack.append(name)
        else:
            run.append(t)
    flush()
    return hoist_block_labels(html(out))


BLOCK_LABELS = ('h', 'cap')


def hoist_block_labels(s):
    # A display:block label (.h / .cap) inside an inline-block chunk widens the chunk
    # and leaves a big gap after the first word. Move the label in front of the chunk.
    out, i = [], 0
    pat = re.compile(r'<span class="ck">(?=<span class="(?:%s)">)' % '|'.join(BLOCK_LABELS))
    while True:
        m = pat.search(s, i)
        if not m:
            out.append(s[i:]); break
        out.append(s[i:m.start()])
        j, depth = m.end(), 0
        while True:
            o = s.find('<span', j); c = s.find('</span>', j)
            if o != -1 and o < c:
                depth += 1; j = o + 5
            else:
                depth -= 1; j = c + 7
                if depth == 0:
                    break
        label = s[m.end():j]
        rest = s[j:]
        lead = len(rest) - len(rest.lstrip(' '))
        out.append(label + '<span class="ck">')
        i = j + lead
    return ''.join(out)
````

#### 📄 FILE: engine/build.py

````python
import argparse
import html
import json
import os
import re
import shutil
import subprocess
import sys
import tempfile
from xml.etree import ElementTree
from collections import Counter
from pathlib import Path

from layout import open_layout, pdf_stamp, toc_pages
from pdf_compat import normalize_glows
import textfix

ENGINE = os.path.dirname(os.path.abspath(__file__))
ROOT = os.path.dirname(ENGINE)          # kit root (assets/, content/, config.json, avartar.md)

ap = argparse.ArgumentParser(description='Build the study-notes PDF')
ap.add_argument('out', nargs='?', default=os.path.join(ROOT, 'out', 'notes.pdf'))
ap.add_argument('--content', default=os.path.join(ROOT, 'content'), help='folder of content/*.html')
ap.add_argument('--config', default=os.path.join(ROOT, 'config.json'))
ap.add_argument('--check-source', action='store_true', help='check question identifiers without rendering')
ARGS = ap.parse_args()
OUT = os.path.abspath(ARGS.out)
CFG = json.load(open(ARGS.config, encoding='utf-8'))
MODE = CFG.get('mode', 'lecture')
if MODE not in {'lecture', 'textbook'}:
    sys.exit('config.json의 mode는 lecture 또는 textbook이어야 합니다.')
QUESTION_LANGUAGE = CFG.get('question_language', 'en')
if not isinstance(QUESTION_LANGUAGE, str) or not re.fullmatch(
    r'[a-zA-Z]{2,8}(?:-[a-zA-Z0-9]{1,8})*', QUESTION_LANGUAGE
):
    sys.exit('config.json의 question_language는 en, en-US, ko 같은 언어 태그여야 합니다.')
QUESTION_LANG = f' lang="{QUESTION_LANGUAGE}"'
STRUCTURE = CFG.get('structure_language', 'bilingual')
if STRUCTURE not in ('en', 'bilingual'):
    sys.exit('config.json의 structure_language는 en 또는 bilingual이어야 합니다.')
textfix.EXTRA_TERMS = CFG.get('keep_terms', [])


def load_avatar():
    path = os.path.join(ROOT, 'avartar.md')
    if not os.path.isfile(path):
        return {
            'bubble_call': CFG.get('bubble_call', ''),
            'warn_label': CFG.get('warn_label', '주의!'),
            'cover_credit': CFG.get('cover', {}).get('credit', ''),
            'assets': CFG.get('assets', {}),
        }
    with open(path, encoding='utf-8-sig') as profile:
        block = re.search(r'^```json[ \t]*\n(.*?)^```[ \t]*$', profile.read(), re.M | re.S)
    if not block:
        sys.exit('avartar.md에 JSON 설정 블록이 필요합니다.')
    try:
        settings = json.loads(block.group(1))
    except json.JSONDecodeError as error:
        sys.exit(f'avartar.md의 JSON 설정을 확인하세요. {error}')
    if not isinstance(settings, dict) or not isinstance(settings.get('assets', {}), dict):
        sys.exit('avartar.md의 JSON 설정과 assets는 객체여야 합니다.')
    return settings


AVATAR = load_avatar()
CALL = html.escape(AVATAR.get('bubble_call', ''))
WARN = html.escape(AVATAR.get('warn_label', '주의!'))
CREDIT = html.escape(AVATAR.get('cover_credit', ''))
A = AVATAR.get('assets', {})
AV = html.escape(A.get('avatar', 'assets/avatar.png'))
WF = html.escape(A.get('warn_face', 'assets/warn.png'))
CA = html.escape(A.get('cover_art', 'assets/cover.jpg'))


def find_katex():
    local = Path(ROOT, '.katex', 'node_modules', 'katex', 'dist')
    for candidate in (local, Path('/opt/npm-tools/node_modules/katex/dist')):
        if (candidate / 'katex.min.js').is_file():
            return candidate
    npm = shutil.which('npm')
    if not npm:
        sys.exit('KaTeX를 찾지 못했습니다. npm을 설치하거나 .katex/node_modules/katex/dist를 준비하세요.')
    result = subprocess.run([npm, 'root', '-g'], capture_output=True, encoding='utf-8')
    if result.returncode == 0 and result.stdout.strip():
        candidate = Path(result.stdout.strip(), 'katex', 'dist')
        if (candidate / 'katex.min.js').is_file():
            return candidate
    print('KaTeX not found -> installing into .katex/ (npm)')
    subprocess.run([npm, 'install', '--prefix', os.path.join(ROOT, '.katex'), 'katex'], check=True)
    return local


def attrs(s):
    return dict(re.findall(r'(\w+)="(.*?)"', s, re.S))


def check_source(markup):
    markup = re.sub(r'<!--.*?-->', '', markup, flags=re.S)

    def identifiers(tag, attribute):
        pattern = rf'<{tag}(?=\s|>)([^>]*)>'
        return [attrs(match).get(attribute, '').strip() for match in re.findall(pattern, markup)]

    issues = []

    def report(label, values):
        if values:
            issues.append(f'{label} · {", ".join(sorted(values))}')

    def duplicates(values):
        return {value for value, count in Counter(values).items() if value and count > 1}

    numbers = {'prob': [], 'sol': []}
    chapter = ''
    for tag, raw_attrs in re.findall(r'<(divider|phead|solhead|prob|sol)(?=\s|>)([^>]*)>', markup):
        fields = attrs(raw_attrs)
        if tag not in numbers:
            chapter = fields.get('chapter', '').strip()
            continue
        number = fields.get('no', '').strip()
        if not number:
            issues.append('연습문제 또는 해설에 번호가 없습니다.')
            continue
        scope = fields.get('chapter', chapter).strip()
        numbers[tag].append((scope, number))

    def display_ids(keys):
        return [f'{scope}.{number}' if scope else number for scope, number in keys]

    problems = numbers['prob']
    answers = numbers['sol']
    report('중복 연습문제 ID', display_ids(duplicates(problems)))
    report('중복 해설 ID', display_ids(duplicates(answers)))
    report('해설이 없는 연습문제', display_ids(set(problems) - set(answers)))
    report('문제가 없는 해설', display_ids(set(answers) - set(problems)))

    if CFG.get('source_inventory'):
        path = Path(ARGS.config).resolve().parent / CFG['source_inventory']
        try:
            inventory = json.loads(path.read_text(encoding='utf-8-sig'))
        except (OSError, ValueError) as error:
            sys.exit(f'출처 목록을 읽을 수 없습니다. {path}\n{error}')
        if not isinstance(inventory, dict) or not {'problem_ids', 'selected_problems'}.intersection(inventory):
            sys.exit('출처 목록에는 problem_ids 또는 selected_problems가 필요합니다.')

        def id_list(values):
            return isinstance(values, list) and all(
                isinstance(value, str) and value and value == value.strip() for value in values
            )

        if 'selected_problems' in inventory:
            chapters = inventory['selected_problems']
            if not isinstance(chapters, dict) or not chapters:
                sys.exit('selected_problems에 원본의 단원과 지정 문항 번호를 작성하세요.')
            selected = []
            for scope, ids in chapters.items():
                if scope != scope.strip() or not id_list(ids) or not ids:
                    sys.exit(f'selected_problems의 단원과 문항 번호를 확인하세요. {scope!r}')
                selected.extend((scope, number) for number in ids)
            report('지정 목록의 중복 문항', display_ids(duplicates(selected)))
            report('원고에 누락된 지정 문제', display_ids(set(selected) - set(problems)))
            report('원고에 누락된 지정 해설', display_ids(set(selected) - set(answers)))

        if 'problem_ids' in inventory:
            expected = inventory['problem_ids']
            if not id_list(expected):
                sys.exit('출처 목록의 problem_ids에 문항 ID를 문자열 목록으로 작성하세요.')
            actual = [value for value in identifiers('ex', 'source_id') if value]
            report('출처 목록의 중복 ID', duplicates(expected))
            report('원고의 중복 출처 ID', duplicates(actual))
            report('원고에 누락된 원서 문항', set(expected) - set(actual))
            report('출처 목록 밖의 원고 문항', set(actual) - set(expected))

    if issues:
        sys.exit('\n'.join(issues))


def check_rendered_content(page):
    issues = ['수식 오류 · ' + message for message in page.evaluate('window.mathErrors')]
    if QUESTION_LANGUAGE.split('-', 1)[0].lower() == 'en':
        issues.extend(page.locator('.q, .qq, .pq .c').evaluate_all(r"""nodes => nodes.flatMap(e => {
            const question = e.cloneNode(true);
            const annotations = '.tags, .pts, .katex-mathml, figcaption, .fig .cap, .source-figure .cap, svg';
            question.querySelectorAll(annotations).forEach(node => node.remove());
            const text = question.textContent.trim();
            if (!/\p{Script=Hangul}/u.test(text)) return [];
            const box = e.closest('.example, .exam, .pq');
            const label = box?.querySelector('.lab, .t1, .n')?.textContent.trim() || '';
            return ['영어 문제의 한글 표기 · ' + label + ' · ' + text.slice(0, 110)];
        })"""))
    if STRUCTURE == 'en':
        issues.extend(page.locator(
            'h1, h2, h3, th, .toc li, .toc .wk small, .divider .label, '
            '.divider li, .divider .wkn, .practice-head .big, .practice-head .wk, '
            '.lab, .exam .t1, .exam .t2, figcaption b, .fig .cap b'
        ).evaluate_all(r'''nodes => nodes.filter(e => e.getClientRects().length)
            .map(e => e.innerText.trim()).filter(t => /\p{Script=Hangul}/u.test(t))
            .map(t => '영어 제목 또는 레이블의 한글 표기 · ' + t)'''))
    if issues:
        sys.exit('\n'.join(dict.fromkeys(issues)))


def tagclass(t):
    t = t.strip()
    if '기출' in t or 'Past Exam' in t: return 'tp x'
    if 'HINT' in t or '힌트' in t: return 'tp h'
    return 'tp'

def expand(s):
    s = re.sub(r'<(avatar|miku)>(.*?)</\1>', lambda m: f'<div class="miku"><img src="{AV}"><div class="bub"><span class="call">{CALL}</span> {m.group(2)}</div></div>', s, flags=re.S)
    s = re.sub(r'<warn>(.*?)</warn>', lambda m: f'<div class="wrapw"><div class="warn"><span class="wl">{WARN}</span> {m.group(1)}</div><img class="wav" src="{WF}"></div>', s, flags=re.S)
    def div(m):
        a = attrs(m.group(1)); body = m.group(2)
        lab = a.get("lab", "Chapter" if STRUCTURE == "en" else "단원")
        return (f'<section class="divider" data-tocpart="{a["no"]}|{a["title"]}|{lab}|{a.get("kr", "").split(" · ")[0]}"><div class="frame"></div><div class="inner">'
                f'<div class="label">{lab}</div><div class="num">{a["no"]}</div><div class="title" role="heading" aria-level="1">{a["title"]}</div>'
                f'<div class="kor">{a.get("kr", "")}</div><div class="wkn">{a.get("wk","")}</div><div class="bar"></div><ol>{body}</ol></div></section>')
    s = re.sub(r'<divider(.*?)>(.*?)</divider>', div, s, flags=re.S)
    def topic(m):
        a = attrs(m.group(1))
        tag = ''
        if a.get('ex'): tag += f'<span class="tag">{a["ex"]}</span>'
        if a.get('hint'): tag += f'<span class="tag h">{a["hint"]}</span>'
        toc = a.get('toc', a['title'])
        cls = 'topic flow' if a.get('page') == 'flow' else 'topic'
        return (f'<section class="{cls}" data-toc="{html.escape(html.unescape(toc))}"><h2 class="t"><span class="no">{a["no"]}</span>'
                f'<span class="topic-name">{a["title"]}</span><span class="kr">{a.get("kr","")}</span>{tag}</h2>')
    s = re.sub(r'<topic(\s[^>]*)>', topic, s)
    s = s.replace('</topic>', '</section>')
    s = re.sub(r'<ex(\s[^>]*)?>', lambda m: f'<div class="example"><span class="lab">{attrs(m.group(1) or "").get("lab","Example" if STRUCTURE == "en" else "예시")}</span>', s)
    s = s.replace('</ex>', '</div>')
    s = s.replace('<qq>', f'<div class="q"{QUESTION_LANG}>').replace('</qq>', '</div>')
    s = re.sub(r'<so>', '<div class="sol">', s); s = s.replace('</so>', '</div>')
    def exam(m, cls):
        a = attrs(m.group(1))
        return f'<div class="exam{cls}"><div class="hd"><span class="t1">{a.get("t1","")}</span><span class="t2">{a.get("t2","")}</span></div><div class="bd">'
    s = re.sub(r'<exam(\s[^>]*)>', lambda m: exam(m, ''), s); s = s.replace('</exam>', '</div></div>')
    s = re.sub(r'<hint(\s[^>]*)>', lambda m: exam(m, ' hint'), s); s = s.replace('</hint>', '</div></div>')
    s = s.replace('<eq>', f'<div class="qq"{QUESTION_LANG}>').replace('</eq>', '</div>')
    s = re.sub(r'<ea>', '<div class="ans">', s); s = s.replace('</ea>', '</div>')
    def phead(m):
        a = attrs(m.group(1))
        return (f'<div class="pg"><div class="practice-head" data-toc="{html.escape(html.unescape(a["toc"]))}">'
                f'<span class="big" role="heading" aria-level="2">{a["big"]}</span><span class="kr">{a["kr"]}</span><span class="wk">{a["wk"]}</span><div class="desc">{m.group(2)}</div></div>')
    s = re.sub(r'<phead(.*?)>(.*?)</phead>', phead, s, flags=re.S)
    # 27 rows cover the full 247mm practice page. The work area clips the excess.
    work_rules = '<div class="work-rules" aria-hidden="true">' + '<div></div>' * 27 + '</div>'
    def prob(m):
        a = attrs(m.group(1)); body = m.group(2)
        tags = ''.join(f'<span class="{tagclass(t)}">{t.strip()}</span>' for t in a.get('tags', '').split('|') if t.strip())
        inner = f'<div class="pq"><div class="n">{a["no"]}</div><div class="c"{QUESTION_LANG}><div class="tags">{tags}</div>{body}</div></div><div class="work">{work_rules}</div></div>'
        return inner if a.get('first') else '<div class="pg">' + inner
    s = re.sub(r'<prob(.*?)>(.*?)</prob>', prob, s, flags=re.S)
    def shead(m):
        a = attrs(m.group(1))
        return (f'<div class="practice-head solhead" data-toc="{html.escape(html.unescape(a["toc"]))}">'
                f'<span class="big" role="heading" aria-level="2">{a["big"]}</span><span class="kr">{a["kr"]}</span><span class="wk">{a["wk"]}</span></div>')
    s = re.sub(r'<solhead(.*?)>\s*</solhead>', shead, s, flags=re.S)
    def sol(m):
        a = attrs(m.group(1))
        return f'<div class="ps"><div class="n">{a["no"]}</div><div class="c">{m.group(2)}</div></div>'
    s = re.sub(r'<sol(\s[^>]*)>(.*?)</sol>', sol, s, flags=re.S)
    s = re.sub(r'<s>\((\w+)\)</s>', r'<span class="ss">(\1)</span>', s)
    return s

def cover():
    c = CFG.get('cover', {})
    chips = ''.join(f'<span class="chip">{x}</span>' for x in c.get('chips', []))
    h1 = ''.join(f'<span>{x}</span>' for x in c.get('title_lines', ['Study', 'Notes']))
    credit = f'<div class="credit">{CREDIT}</div>' if CREDIT else ''
    return f'''<section class="cover"><img class="art" src="{CA}"><div class="shade"></div><div class="titlebox">
<div class="eyebrow">{c.get('eyebrow', 'STUDY NOTES')}</div><h1>{h1}</h1><div class="rule"></div>
<div class="sub">{c.get('sub_html', '')}</div>
<div class="meta">{chips}</div></div>{credit}</section>'''


def collect(body):
    entries = []
    pat = re.compile(r'<(section|div) class="[^"]*" data-(tocpart|toc)="([^"]*)"[^>]*>')
    def mark(m):
        if m.group(2) == 'toc' and not m.group(3).strip():
            return m.group(0)
        entry_id = len(entries) + 1
        entries.append((entry_id, m.group(2), html.unescape(m.group(3))))
        return m.group(0)[:-1] + f' id="neon-toc-{entry_id}">'
    return pat.sub(mark, body), entries

def toc_html(entries, pages):
    groups = []
    cur = None
    for i, kind, txt in entries:
        pg = pages.get(i, '00')
        if kind == 'tocpart':
            no, t, lab, en = txt.split('|')
            cur = {'no': no, 't': f'<a href="#neon-toc-{i}">{html.escape(t)}</a>', 'lab': lab, 'en': en, 'rows': []}
            groups.append(cur)
        else:
            if cur is None:
                cur = {'no': '00', 't': 'Guide', 'lab': 'Start' if STRUCTURE == 'en' else '시작', 'en': '시작하기', 'rows': []}
                groups.append(cur)
            cls = ' class="ex"' if ('기출' in txt or 'Past Exam' in txt) else (' class="hn"' if 'HINT' in txt else '')
            en, _, ko = txt.partition('||')
            kos = f'<span class="tko">{html.escape(ko)}</span>' if ko else ''
            cur['rows'].append(f'<li{cls}><a href="#neon-toc-{i}"><span>{html.escape(en)}{kos}</span><span class="tpg">{pg}</span></a></li>')
    out = []
    for g in groups:
        out.append(f'<div class="wk"><div class="n"><small>{g["lab"]}</small>{g["no"]}</div><div><div class="t">{g["t"]} <span class="kr">· {g["en"]}</span></div><ul>{"".join(g["rows"])}</ul></div></div>')
    return ('<section class="toc"><h2 class="big">Contents</h2><div class="lead">' + CFG.get('toc_lead_html', '') + '</div>' + ''.join(out) + '</section>')

def page_html(body, toc, katex):
    css = Path(ENGINE, 'style.css').read_text(encoding='utf-8').replace('__FOOTER__', CFG.get('footer', '').replace('"', ''))
    for family, filename, weight in (
        ('Poppins', 'Poppins-SemiBold.ttf', '600'),
        ('Poppins', 'Poppins-Bold.ttf', '700 900'),
        ('Inter', 'Inter-Variable.ttf', '100 900'),
        ('Noto Sans CJK KR', 'NotoSansKR-VF.ttf', '100 900'),
    ):
        font = Path(ROOT, 'assets', filename)
        if font.is_file():
            css += f'@font-face{{font-family:"{family}";src:url("{font.as_uri()}");font-weight:{weight}}}'
    base_url = html.escape(Path(ROOT).as_uri() + '/')
    katex_url = html.escape(katex.as_uri())
    return f'''<!DOCTYPE html><html lang="ko"><head><meta charset="utf-8">
<base href="{base_url}"><link rel="stylesheet" href="{katex_url}/katex.min.css"><style>{css}</style></head><body data-structure="{STRUCTURE}">
{cover()}{toc}{body}
<script src="{katex_url}/katex.min.js"></script><script src="{katex_url}/contrib/auto-render.min.js"></script>
<script>
window.mathErrors = [];
renderMathInElement(document.body,{{
    delimiters:[{{left:"$$",right:"$$",display:true}},{{left:"$",right:"$",display:false}}],
    throwOnError:true,
    errorCallback: (message, error) => window.mathErrors.push((message + " " + error.message).slice(0, 220))
}});
</script>
</body></html>'''

def bookmark_targets(page):
    return page.evaluate(r"""() => {
        const targets = [];
        const headings = 'section.cover h1, section.toc h2, .divider .title, h2.t, h3.s, .practice-head .big';
        for (const heading of document.querySelectorAll(headings)) {
            const section = heading.closest('.topic,.divider,.practice-head,.cover,.toc');
            let level = 1;
            if (heading.matches('h2.t,.practice-head .big')) level = 2;
            if (heading.matches('h3.s')) level = 3;
            const id = (level !== 3 && section?.id) || 'neon-detail-' + (targets.length + 1);
            // Prefer the clean Contents label for topics with an exam or hint badge.
            let label = heading.innerText.trim();
            if (heading.matches('h2.t') && section?.dataset.toc) {
                const [primary, translation] = section.dataset.toc.split('||');
                label = document.body.dataset.structure === 'bilingual' && translation
                    ? primary + ' · ' + translation : primary;
            }
            label = label.split(/\s+/).join(' ');
            // Place a zero-width proof mark in the same text run as the printed title.
            const text = document.createTreeWalker(heading.querySelector('.topic-name') || heading, NodeFilter.SHOW_TEXT);
            let first;
            const range = document.createRange();
            while ((first = text.nextNode())) {
                range.selectNodeContents(first);
                if (first.textContent.trim() && range.getBoundingClientRect().width > 0) break;
            }
            if (!first) throw new Error('책갈피의 표시 제목을 확인하세요: ' + label);
            const run = document.createElement('bdi');
            range.surroundContents(run);
            const mark = document.createElement('i');
            mark.className = 'heading-marker';
            mark.textContent = 'QZHD' + targets.length + 'ZQ';
            run.prepend(mark);
            targets.push([level, label, id]);
        }
        return targets;
    }""")


def printed_headings(path, bookmarks):
    result = subprocess.run(['pdftotext', '-bbox', '-enc', 'UTF-8', str(path), '-'],
                            capture_output=True, check=True)
    positions = {}
    for number, page in enumerate(ElementTree.fromstring(result.stdout).iterfind('.//{*}page'), 1):
        height = float(page.attrib['height'])
        for word in page.iterfind('.//{*}word'):
            match = re.search(r'QZHD(\d+)ZQ', word.text or '')
            if match:
                index = int(match[1])
                positions[index] = (number, float(word.attrib['xMin']),
                                    min(height, height - float(word.attrib['yMin']) + 12))
    for index, bookmark in enumerate(bookmarks):
        if index not in positions:
            sys.exit(f'인쇄한 제목의 위치를 확인하지 못했습니다. {bookmark[1]}')
        bookmark.append(positions[index])


def render_pdf(body, entries, out):
    from playwright.sync_api import sync_playwright

    katex = find_katex()
    with tempfile.TemporaryDirectory(dir=out.parent) as temp_dir, sync_playwright() as playwright:
        source = Path(temp_dir, 'build.html')
        draft = Path(temp_dir, 'build.pdf')
        browser = playwright.chromium.launch(executable_path=os.environ.get('STUDY_NOTES_CHROMIUM'))
        page = browser.new_page(viewport={'width': 627, 'height': 900})
        page.emulate_media(media='print')
        pages = {}
        for attempt in range(1, 5):
            html_text = page_html(body, toc_html(entries, pages), katex)
            source.write_text(html_text, encoding='utf-8')
            open_layout(page, source)
            if attempt == 1:
                check_rendered_content(page)
            bookmarks = bookmark_targets(page)
            page.pdf(path=draft, prefer_css_page_size=True, print_background=True, tagged=False)
            printed_headings(draft, bookmarks)
            actual = toc_pages(draft)
            for _, _, target, (number, _, _) in bookmarks:
                match = re.fullmatch(r'neon-toc-(\d+)', target)
                if match and int(match[1]) in actual:
                    actual[int(match[1])] = f'{number:02d}'
            missing = [entry[0] for entry in entries if entry[0] not in actual]
            if missing:
                sys.exit(f'목차 항목의 쪽을 확인하지 못했습니다. 항목 번호 {missing}')
            if actual == pages:
                break
            pages = actual
        else:
            sys.exit('네 번 렌더한 뒤에도 목차 쪽 번호가 일치하지 않습니다. 목차 길이와 쪽 나눔을 확인하세요.')
        # Visibility changes ink only. Keep the measured layout for the searchable final PDF.
        page.add_style_tag(content='.heading-marker{visibility:hidden !important}')
        page.pdf(path=draft, prefer_css_page_size=True, print_background=True, tagged=False)
        browser.close()
        compatible = Path(temp_dir, 'compatible.pdf')
        glow_count = normalize_glows(draft, compatible, bookmarks)
        if not glow_count:
            sys.exit('PDF에서 네온 글자 발광을 확인하지 못했습니다. 인쇄 CSS와 Chromium 출력을 확인하세요.')
        if toc_pages(compatible) != pages:
            sys.exit('발광 효과를 변환한 뒤 목차 위치가 달라졌습니다.')
        compatible.replace(draft)
        print(f'PDF 발광 마스크 변환 {glow_count}개')
        source.write_text(pdf_stamp(draft) + '\n' + html_text, encoding='utf-8')
        source.replace(out.with_name(out.name + '.html'))
        draft.replace(out)
    print(f'목차 확인 완료 ({attempt}회 렌더)')


if __name__ == '__main__':
    sys.stdout.reconfigure(encoding='utf-8')
    files = sorted(Path(ARGS.content).glob('*.html'))
    if not files: sys.exit(f'no content/*.html in {ARGS.content}')
    markup = '\n'.join(path.read_text(encoding='utf-8-sig') for path in files)
    check_source(markup)
    if ARGS.check_source:
        print('원고 번호 점검 완료')
        sys.exit(0)
    for program in ('pdftotext', 'pdfinfo'):
        if not shutil.which(program):
            sys.exit(f'Poppler 도구가 필요합니다. {program}')
    Path(OUT).parent.mkdir(parents=True, exist_ok=True)
    body = expand(markup)
    body = textfix.fix(body)
    body, entries = collect(body)
    render_pdf(body, entries, Path(OUT))
    info = subprocess.run(['pdfinfo', OUT], capture_output=True, encoding='utf-8', check=True).stdout
    print('pages:', re.search(r'^Pages:\s+(\d+)', info, re.M).group(1))
    print('pdf:', OUT)
````

#### 📄 FILE: engine/check.py

````python
"""Layout checks after a build:  python3 engine/check.py out/notes.pdf
Reports layout defects and pages to inspect. Always look at the contact sheets."""
import os
import re
import subprocess
import sys
import tempfile
from pathlib import Path

from layout import open_layout, pdf_stamp, toc_pages
from PIL import Image, ImageChops
from playwright.sync_api import sync_playwright

sys.stdout.reconfigure(encoding='utf-8')
pdf = Path(sys.argv[1]).resolve()
source = pdf.with_name(pdf.name + '.html')
if not pdf.is_file() or not source.is_file():
    sys.exit(f'검사에 PDF와 해당 빌드의 HTML이 필요합니다. 먼저 {pdf.name}을 다시 빌드하세요.')
with source.open(encoding='utf-8') as saved_html:
    if saved_html.readline().strip() != pdf_stamp(pdf):
        sys.exit(f'PDF와 빌드 HTML이 일치하지 않습니다. {pdf.name}을 다시 빌드하세요.')
sheets = pdf.parent / 'sheets' / pdf.stem

JS = r'''()=>{
const out=[]; const T=1.5;
const desc=e=>((typeof e.className=='string'&&e.className)?'.'+e.className:e.tagName)+' «'+e.textContent.replace(/\s+/g,' ').slice(0,45)+'»';
const vis=e=>{const r=e.getBoundingClientRect();return r.width>0&&r.height>0};
// 1) text overflowing its box (nowrap pieces, bold terms, table cells, boxes)
document.querySelectorAll('.nb, b, td, .kt').forEach(e=>{let c=e.tagName=='TD'?e:e.parentElement;while(c&&getComputedStyle(c).display.startsWith('inline'))c=c.parentElement;
  const cr=c.getBoundingClientRect(),er=e.getBoundingClientRect();const pr=e.tagName=='TD'?0:(parseFloat(getComputedStyle(c).paddingRight)||0);
  if(er.right>cr.right-pr+1)out.push('OVERFLOW '+Math.round(er.right-cr.right+pr)+'px '+desc(e))});
document.querySelectorAll('table, .formula, .pq, .example, .exam, .concept, .laws>div, .bub').forEach(e=>{if(e.scrollWidth>e.clientWidth+2)out.push('BOX-OVERFLOW '+desc(e))});
// 2) sibling blocks overlapping (grid/flex cells, e.g. keyword column over description)
document.querySelectorAll('body *').forEach(e=>{if(e.closest('.katex')||e.closest('svg'))return;
  const kids=[...e.children].filter(c=>{const d=getComputedStyle(c);return vis(c)&&d.position!='absolute'&&d.display!='inline'});
  for(let i=0;i<kids.length;i++)for(let j=i+1;j<kids.length;j++){const a=kids[i].getBoundingClientRect(),b=kids[j].getBoundingClientRect();
    const ix=Math.min(a.right,b.right)-Math.max(a.left,b.left)-T, iy=Math.min(a.bottom,b.bottom)-Math.max(a.top,b.top)-T;
    if(ix>0&&iy>0&&ix*iy>4)out.push('SIBLING-OVERLAP '+desc(kids[i])+' X '+desc(kids[j]))}});
// 3) text drawn on top of other text
const items=[];const w=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT);let n;
while(n=w.nextNode()){if(!n.textContent.trim())continue;const p=n.parentElement;if(!p||p.closest('.katex,script,style,.mk,.divider,.practice-head'))continue;
  const r=document.createRange();r.selectNodeContents(n);for(const q of r.getClientRects())if(q.width>1&&q.height>1)items.push({r:q,node:n,t:n.textContent.trim().slice(0,30)})}
document.querySelectorAll('.katex').forEach(k=>{for(const q of k.getClientRects())if(q.width>1)items.push({r:q,node:k,t:'$'+k.textContent.slice(0,25)})});
const B={};items.forEach((it,i)=>{for(let b=Math.floor(it.r.top/30);b<=Math.floor(it.r.bottom/30);b++)(B[b]=B[b]||[]).push(i)});const seen=new Set();
for(const b in B){const L=B[b];for(let x=0;x<L.length;x++)for(let y=x+1;y<L.length;y++){const a=items[L[x]],c=items[L[y]];if(a.node===c.node)continue;
  if(a.node.contains&&a.node.contains(c.node))continue;if(c.node.contains&&c.node.contains(a.node))continue;
  const ix=Math.min(a.r.right,c.r.right)-Math.max(a.r.left,c.r.left),iy=Math.min(a.r.bottom,c.r.bottom)-Math.max(a.r.top,c.r.top);
  const k=L[x]+'_'+L[y];if(ix>2&&iy>Math.min(a.r.height,c.r.height)*0.35&&!seen.has(k)){seen.add(k);out.push('TEXT-OVERLAP «'+a.t+'» X «'+c.t+'»')}}}
// 4) SVG labels clipped by the figure edge
document.querySelectorAll('svg text').forEach(t=>{const s=t.ownerSVGElement.getBoundingClientRect(),r=t.getBoundingClientRect();if(r.right>s.right+1||r.left<s.left-1||r.bottom>s.bottom+2||r.top<s.top-2)out.push('SVG-CLIPPED «'+t.textContent+'»')});
// 5) a block label (.h/.cap) stuck inside a chunk -> big gap after first word
document.querySelectorAll('.ck .h, .ck .cap').forEach(e=>out.push('LABEL-IN-CHUNK '+desc(e)));
// 6) element taller than one page (cannot be kept together)
document.querySelectorAll('.keep,.concept,.formula,.example,.exam,table,.miku,.wrapw,.ps,.fig,.laws').forEach(e=>{const h=e.getBoundingClientRect().height;if(h>925)out.push('TOO-TALL '+Math.round(h)+'px '+desc(e))});
document.querySelectorAll('.pg').forEach(e=>{
  if(e.scrollHeight>e.clientHeight+2)out.push('PAGE-CLIPPED '+desc(e));
});
return [...new Set(out)]}'''

with sync_playwright() as playwright:
    browser = playwright.chromium.launch(executable_path=os.environ.get('STUDY_NOTES_CHROMIUM'))
    page = browser.new_page(viewport={'width': 627, 'height': 900})
    page.emulate_media(media='print')
    open_layout(page, source)
    issues = page.evaluate(JS)
    divider_ids = page.locator('section.divider[id^="neon-toc-"]').evaluate_all(
        "nodes => nodes.map(n => Number(n.id.split('-').pop()))")
    browser.close()

# Sparse pages are candidates for visual inspection. Dividers and short solutions can be valid.
text = subprocess.run(['pdftotext', '-layout', '-enc', 'UTF-8', str(pdf), '-'],
                      capture_output=True, encoding='utf-8', check=True).stdout
review = {}
divider_pages = {int(pg) for entry, pg in toc_pages(pdf).items() if entry in divider_ids}
work_pages = set()
texts = text.removesuffix('\f').split('\f')
for number, page_text in enumerate(texts, 1):
    length = len(''.join(page_text.split()))
    if any(label in page_text for label in ('풀이 공간', 'Work Area')):
        work_pages.add(number)
    elif number > 1 and length < 160 and number not in divider_pages:
        review[number] = f'SPARSE-PAGE p{number} ({length} chars)'


def unused_bottom(image):
    """Fraction of the A4 body below the last visible mark, excluding margins and footer."""
    w, h = image.size
    body = image.crop((int(w * 22/210), int(h * 24/297), int(w * 188/210), int(h * 272/297))).convert('RGB')
    background = Image.new('RGB', body.size, image.convert('RGB').getpixel((int(w * .05), h // 2)))
    bounds = ImageChops.difference(body, background).convert('L').point(lambda x: 255 if x > 12 else 0).getbbox()
    return (body.height - bounds[3]) / body.height if bounds else 1.0

# contact sheets: 6 pages per image, look at EVERY sheet
sheets.mkdir(parents=True, exist_ok=True)
with tempfile.TemporaryDirectory() as temp_dir:
    folder = Path(temp_dir)
    subprocess.run(['pdftoppm', '-r', '62', '-png', str(pdf), str(folder / 'pg')], check=True)
    images = sorted(folder.glob('pg-*.png'), key=lambda path: int(path.stem.rsplit('-', 1)[-1]))
    for old in sheets.glob('sheet[0-9]*.png'):
        old.unlink()
    for start in range(0, len(images), 6):
        with Image.open(images[start]) as first:
            width, height = first.size
        with Image.new('RGB', (width * 3 + 20, height * 2 + 10), 'white') as sheet:
            for index, path in enumerate(images[start:start + 6]):
                with Image.open(path) as frame:
                    sheet.paste(frame, (index % 3 * (width + 10), index // 3 * (height + 10)))
                    number = start + index + 1
                    if number > 1 and number not in divider_pages and number not in work_pages:
                        gap = unused_bottom(frame)
                        if gap >= .40:
                            review[number] = f'BOTTOM-GAP p{number} ({gap:.0%} of body height)'
            sheet.save(sheets / f'sheet{start // 6:02d}.png')

print(f'{len(issues)} issue(s), {len(review)} page(s) to review')
for message in issues + list(review.values()):
    print(' ', message)
print('contact sheets:', sheets)
sys.exit(1 if issues else 0)
````

#### 📄 FILE: engine/layout.py

````python
from hashlib import sha256
import re
import pikepdf


def pdf_stamp(pdf):
    digest = sha256()
    with pdf.open('rb') as stream:
        for chunk in iter(lambda: stream.read(1024 * 1024), b''):
            digest.update(chunk)
    return f'<!-- PDF SHA-256 {digest.hexdigest()} -->'


def toc_pages(path):
    """Read the destinations that the printed contents links actually use."""
    with pikepdf.open(path) as document:
        numbers = {page.objgen: n for n, page in enumerate(document.pages, 1)}
        dests = document.Root.get('/Dests', {})
        pages = {}
        for page in document.pages:
            for link in page.get('/Annots', []):
                key = str(link.get('/Dest', ''))
                match = re.fullmatch(r'/neon-toc-(\d+)', key)
                if match and key in dests:
                    pages[int(match[1])] = f'{numbers[dests[key][0].objgen]:02d}'
        return pages


PREPARE = """() => {
    for (const heading of document.querySelectorAll('h3.s')) {
        const next = heading.nextElementSibling;
        if (!next) continue;
        const wrapper = document.createElement('div');
        wrapper.className = 'keep';
        heading.before(wrapper);
        wrapper.append(heading, next);
    }
    for (const chunk of document.querySelectorAll('.ck')) {
        const lineHeight = parseFloat(getComputedStyle(chunk).lineHeight) || 20;
        const range = document.createRange();
        range.selectNodeContents(chunk);
        const lines = [];
        for (const rect of range.getClientRects()) {
            if (rect.height < 2) continue;
            if (!lines.some(y => Math.abs(y - rect.bottom) < lineHeight * 0.6)) {
                lines.push(rect.bottom);
            }
        }
        if (lines.length > 1) chunk.classList.add('flow');
    }
}"""


def open_layout(page, source):
    page.goto(source.as_uri(), wait_until='load')
    if not page.evaluate("typeof renderMathInElement === 'function'"):
        raise SystemExit('KaTeX 파일을 불러오지 못했습니다.')
    broken_images = page.evaluate("""() => Array.from(document.images)
        .filter(img => img.loading !== 'lazy' && !img.naturalWidth)
        .map(img => img.getAttribute('src') || '(src 없음)')""")
    if broken_images:
        raise SystemExit(f'이미지 경로를 확인하세요. {", ".join(dict.fromkeys(broken_images))}')
    page.evaluate("async () => { await document.fonts.ready; }")
    page.evaluate(PREPARE)
````

#### 📄 FILE: engine/pdf_compat.py

````python
"""Replace Chromium's grayscale glow groups with colored images and image alpha."""
from hashlib import sha256
import zlib

import pikepdf as pdf


def _shadow_source(state):
    mask = state.get('/SMask')
    if not isinstance(mask, pdf.Dictionary) or mask.get('/S') != pdf.Name.Luminosity:
        return None
    group = mask.get('/G')
    if not isinstance(group, pdf.Stream) or group.get('/Subtype') != pdf.Name.Form:
        return None
    if group.get('/Group', {}).get('/CS') != pdf.Name.DeviceGray:
        return None
    if any(key in mask for key in ('/BC', '/TR')) or '/Matrix' in group:
        return None

    resources = group.get('/Resources', {})
    ops = pdf.parse_content_stream(group)
    if [str(op.operator) for op in ops] != ['q', 'cm', 'RG', 'rg', 'gs', 'Do', 'Q']:
        return None
    state_name = str(ops[4].operands[0])
    paint = resources.get('/ExtGState', {}).get(state_name)
    if paint is None or paint.get('/ca', 1) != 1 or paint.get('/BM', pdf.Name.Normal) != pdf.Name.Normal:
        return None
    image = resources.get('/XObject', {}).get(str(ops[5].operands[0]))
    if not isinstance(image, pdf.Stream) or image.get('/Subtype') != pdf.Name.Image:
        return None
    if image.get('/ColorSpace') != pdf.Name.DeviceGray or image.get('/BitsPerComponent') != 8:
        return None
    if any(key in image for key in ('/Decode', '/SMask', '/Mask', '/ImageMask')):
        return None
    if image.get('/Filter') not in (pdf.Name.DCTDecode, pdf.Name.FlateDecode):
        return None
    return image, tuple(ops[1].operands), tuple(group.BBox)


def _glow_tile(document, image, color, cache):
    width, height = image.Width, image.Height
    rgb = bytes(round(component * 255) for component in color)
    key = (width, height, rgb, str(image.Filter),
           str(image.get('/DecodeParms')), sha256(image.read_raw_bytes()).digest())
    if key not in cache:
        with pdf.PdfImage(image).as_pil_image() as grayscale:
            if grayscale.mode != 'L' or grayscale.size != (width, height):
                raise ValueError('발광 마스크의 픽셀 형식을 확인할 수 없습니다.')
            alpha = grayscale.tobytes()
        attributes = dict(Type=pdf.Name.XObject, Subtype=pdf.Name.Image,
                          Width=width, Height=height, BitsPerComponent=8)
        soft_mask = document.make_stream(zlib.compress(alpha), Filter=pdf.Name.FlateDecode,
                                         ColorSpace=pdf.Name.DeviceGray, **attributes)
        cache[key] = document.make_stream(zlib.compress(rgb * (width * height)),
                                          Filter=pdf.Name.FlateDecode,
                                          ColorSpace=pdf.Name.DeviceRGB, SMask=soft_mask, **attributes)
    return cache[key]


def _instruction(operator, *operands):
    return pdf.ContentStreamInstruction(operands, pdf.Operator(operator))


def _shadow_text_run(ops, start, states):
    # Skia emits invisible text next to each shadow image. Its real glyphs follow separately.
    prefix = ops[start:start + 5]
    names = [str(op.operator) for op in prefix]
    if names != ['q', 'cm', 'RG', 'rg', 'gs']:
        return None
    state = states[str(prefix[-1].operands[0])]
    if state.get('/ca') != 0 or set(state.keys()) != {'/ca', '/BM'}:
        return None

    first = start + 5
    end = first
    text_ops = {'Tf', 'Tm', 'Td', 'TD', 'Tj', 'TJ', 'T*', 'Tc', 'Tw', 'Tz', 'TL', 'Ts'}
    while end < len(ops) and str(ops[end].operator) == 'BT':
        end += 1
        while end < len(ops) and str(ops[end].operator) in text_ops:
            end += 1
        if end >= len(ops) or str(ops[end].operator) != 'ET':
            return None
        end += 1
    return (first, end) if end > first else None


def _rewrite_stream(document, owner, resources, shadows, cache):
    is_page = owner.get('/Type') == pdf.Name.Page
    ops = pdf.parse_content_stream(pdf.Page(owner) if is_page else owner)
    objects = pdf.Dictionary(resources.get('/XObject', pdf.Dictionary()))
    states = resources.ExtGState
    used = set()
    updated = []
    stack = []
    color = (0, 0, 0)
    index = 0
    replacements = 0
    hidden_run = None
    while index < len(ops):
        if hidden_run and index == hidden_run[0]:
            index = hidden_run[1]
            hidden_run = None
            continue
        args, operator = ops[index]
        name = str(operator)
        if name == 'q':
            stack.append(color)
        elif name == 'Q':
            color = stack.pop()
        elif name == 'rg':
            color = tuple(args)
        elif name == 'g':
            color = (args[0],) * 3
        elif name in {'k', 'cs', 'sc', 'scn'}:
            color = None

        state_name = str(args[0]) if name == 'gs' else None
        if state_name not in shadows:
            updated.append(ops[index])
            index += 1
            continue

        following = ops[index + 1:index + 4]
        names = [str(op.operator) for op in following]
        if names not in (['re', 'f', 'gs'], ['re', 'f*', 'gs']) or color is None:
            raise ValueError(f'발광 마스크 {state_name}의 그리기 명령을 확인할 수 없습니다.')
        reset = states[str(following[2].operands[0])]
        if reset.get('/SMask') != pdf.Name('/None') or set(reset.keys()) - {'/Type', '/SMask'}:
            raise ValueError(f'발광 마스크 {state_name}의 해제 명령이 예상과 다릅니다.')

        x, y, width, height = following[0].operands
        image, matrix, bounds = shadows[state_name]
        expected = (width, 0, 0, -height, x, y + height)
        if matrix != expected or bounds != (x, y, x + width, y + height):
            raise ValueError(f'발광 마스크 {state_name}의 위치와 채우기 영역이 일치하지 않습니다.')
        glow = pdf.Name('/Glow' + state_name.lstrip('/'))
        objects[str(glow)] = _glow_tile(document, image, color, cache)
        updated.extend((_instruction('q'), _instruction('cm', *expected),
                        _instruction('Do', glow), _instruction('Q')))
        used.add(state_name)
        replacements += 1
        index += 4
        hidden_run = _shadow_text_run(ops, index, states)

    if replacements:
        new_resources = pdf.Dictionary(resources)
        new_resources.ExtGState = pdf.Dictionary({
            name: state for name, state in states.items() if name not in used
        })
        new_resources.XObject = objects
        owner.Resources = new_resources
        contents = pdf.unparse_content_stream(updated)
        if is_page:
            owner.Contents = document.make_stream(contents)
        else:
            owner.write(contents)
    return replacements


def write_bookmarks(document, bookmarks):
    destinations = document.Root.get('/Dests', {})
    with document.open_outline() as outline:
        parents = []
        for level, title, target, (number, left, top) in bookmarks:
            key = '/' + target
            if not title or not 1 <= number <= len(document.pages):
                raise ValueError(f'책갈피 제목과 PDF 목적지를 확인하세요. {title!r} ({target})')
            destination = pdf.Array([document.pages[number - 1].obj, pdf.Name.XYZ, left, top, 0])
            if key in destinations:
                destinations[key] = destination
            while parents and parents[-1][0] >= level:
                parents.pop()
            item = pdf.OutlineItem(title, destination)
            siblings = parents[-1][1].children if parents else outline.root
            siblings.append(item)
            parents.append((level, item))


def normalize_glows(source, output, bookmarks=()):
    """Write output when one or more Skia glow masks were converted."""
    with pdf.Pdf.open(source) as document:
        cache = {}
        count = 0
        for owner in list(document.objects):
            if not isinstance(owner, (pdf.Dictionary, pdf.Stream)):
                continue
            resources = owner.get('/Resources', {})
            shadows = {}
            for name, state in resources.get('/ExtGState', {}).items():
                shadow = _shadow_source(state)
                if shadow is not None:
                    shadows[name] = shadow
            if shadows:
                count += _rewrite_stream(document, owner, resources, shadows, cache)
        if count:
            if bookmarks:
                write_bookmarks(document, bookmarks)
            document.save(output, object_stream_mode=pdf.ObjectStreamMode.disable)
    return count
````

#### 📄 FILE: examples/10_sample.html

````html
<!-- ===== 단원 표지 (단원마다 1개) ===== -->
<divider no="01" title="Number Theory" kr="정수론 · 최대공약수 · 유클리드 호제법" wk="Week 9" lab="Chapter"><li>GCD &amp; Bézout<span class="ko">최대공약수 · 베주 항등식</span><span class="ex">★ Past Exam</span></li><li>Euclidean Algorithm<span class="ko">유클리드 호제법</span><span class="hn">HINT</span></li></divider>

<!-- ===== 소단원 (topic) : 캐릭터 말풍선 → Concept → Formula → 주의 → Example → ★ 기출 ===== -->
<topic no="Chapter 01 · 1-1" title="GCD &amp; Bézout" kr="최대공약수와 베주 항등식" ex="★ Past Exam" toc="1-1 GCD &amp; Bézout's Identity||최대공약수와 베주 항등식">
<avatar>9주차는 <b class="k">물통 퍼즐</b>로 시작했어요. 이 질문이 결국 <b class="k">$\gcd$</b> 하나 계산하는 문제로 바뀌는 게 이번 단원의 핵심이에요.</avatar>

<h3 class="s">Concept<span class="kr">개념</span></h3>
<div class="concept kwbox">
<div class="kw"><div class="kt">Divisibility<span class="ke">나누어떨어짐</span></div><div class="kd"><b class="k">$d \mid a$</b> ⇔ 어떤 정수 $k$에 대해 $a = dk$</div></div>
<div class="kw"><div class="kt">Greatest common divisor<span class="ke">최대공약수</span></div><div class="kd"><b class="k">$\gcd(a,b)$</b> = $a$와 $b$를 <b class="kp">둘 다 나누는 가장 큰 정수</b>. $(a,b)$라고도 써요.</div></div>
</div>

<h3 class="s">Formula<span class="kr">공식</span></h3>
<div class="formula"><span class="cap">Bézout's identity</span>
$$d=\gcd(a,b)\ \Longrightarrow\ \exists\, x,y\in\mathbb Z:\ ax+by=d$$
<div class="note">$d$는 $ax+by$가 가질 수 있는 <b>가장 작은 양수</b>예요.</div></div>
<warn>일반해의 부호! $x$에는 $+t\cdot\frac bd$, $y$에는 $-t\cdot\frac ad$ 처럼 <b>반대 부호</b>여야 해요.</warn>
<div class="laws">
<div><span class="h">만들 수 있다</span>$c$가 $d$의 배수이면 $ax+by=c$ 의 해가 있어요.</div>
<div><span class="h">만들 수 없다</span>$c$가 $d$의 배수가 아니면 절대 못 만들어요.</div>
</div>

<h3 class="s">Example<span class="kr">예시 · 수업 자료</span></h3>
<ex lab="Example 1 · Measuring One Gallon"><qq><b>Given</b> Two unmarked jugs hold 3 and 7 gallons. You may fill, empty, or pour between them.<br><b>Find</b> A sequence that measures exactly 1 gallon.</qq>
<so><figure class="fig"><svg viewBox="0 0 360 44" width="360" role="img" aria-label="Seven gallons partitioned into three, three and one">
<g stroke="#5ef2e6" fill="#173b3b"><rect x="4" y="3" width="150" height="36"/><rect x="154" y="3" width="150" height="36"/><rect x="304" y="3" width="50" height="36" fill="#384017"/></g>
<g fill="#eefaf9" text-anchor="middle" font-size="15"><text x="79" y="27">3 gal</text><text x="229" y="27">3 gal</text><text x="329" y="27">1 gal</text></g></svg>
<figcaption class="cap"><b>Figure 1. Volume in the full jug.</b></figcaption></figure>
그림에서 왼쪽 두 구간은 작은 통이 가득 찼을 때의 양이에요. 눈금이 없어도 가득 찬 순간은 알 수 있으므로, 7갤런에서 정확히 3갤런씩 덜 수 있어요. 큰 통을 채워 작은 통에 한 번 부으면 $7-3=4$갤런이 남아요. 작은 통을 비우고 다시 가득 채우면 큰 통에는 $4-3=1$갤런이 남아요. 덜어 낸 양과 남은 양의 합은 처음의 7갤런이에요.</so></ex>

<h3 class="s">Finding the Coefficients</h3>
<p>두 수의 최대공약수를 원래 두 수의 정수배 합으로 나타내려면 나눗셈에서 나온 나머지를 보관해요. $26$과 $21$을 예로 들어요. $26=21+5$이므로 둘을 모두 나누는 수는 차인 $5$도 나눠요. 반대로 $21$과 $5$를 나누면 합인 $26$도 나눠요. 이 성질 덕분에 작은 수와 나머지로 같은 판단을 반복할 수 있어요.</p>
<table class="grid"><tr><th>Division</th><th>Remainder</th></tr>
<tr><td>$26=21\cdot1+5$</td><td>$5=26-21$</td></tr>
<tr><td class="hl">$21=5\cdot4+1$</td><td class="hl">$1=21-4\cdot5$</td></tr></table>
<p>다음 나눗셈은 $5=5\cdot1+0$이므로 마지막 양의 나머지 $1$이 최대공약수예요. 이제 표의 오른쪽을 아래에서 위로 읽어요. $1=21-4\cdot5$에서 $5$를 $26-21$로 바꾸면 $1=-4\cdot26+5\cdot21$이에요. 계수의 순서를 확인하려면 대입해 보세요. $-104+105=1$이에요.</p>

<h3 class="s">2025 Final<span class="kr">기출</span></h3>
<exam t1="★ Past Exam · 2025 Final Problem 1" t2="2025 L / 1216 L Jugs (3pt)"><eq>You have unmarked jugs of capacities $2025\,\mathrm L$ and $1216\,\mathrm L$ and a water supply. Using only fills, empties, and pours between jugs, find the smallest positive volume you can measure.</eq>
<ea><p>유클리드 호제법을 쓰면 나머지가 $809,407,402,5,2,1,0$ 순서로 나와요.</p>
<p>마지막 0이 아닌 나머지는 $1$이므로 $\gcd(2025,1216)=1$이에요. 따라서 만들 수 있는 가장 작은 양은 <span class="fa">1 L</span>예요.</p></ea></exam>

<hint t1="★ Instructor Hint" t2="Counting Euclidean Steps"><eq>How many divisions does the Euclidean algorithm take to compute $\gcd(89,55)$, including the final division with remainder zero?</eq>
<ea>나머지가 $34,21,13,8,5,3,2,1,0$ 순서로 나와요. 나머지가 0이 되는 마지막 나눗셈까지 세면 <b>9번</b>이에요.</ea></hint>
</topic>

<!-- ===== 단원별 연습문제 : 한 문제 = 한 페이지 + 풀이 공간 ===== -->
<phead chapter="01" wk="Chapter 01" big="Practice · Number Theory" kr="연습문제 01" toc="Practice 01 · Number Theory||연습문제 01 · 정수론">기출 1번 스타일 중심이에요. 해설은 책 맨 뒤 <b>해설</b>에 있어요.</phead>
<prob no="1" tags="★ Past Exam Variant" first="1"><p>You have unmarked jugs of capacities $1001\,\mathrm L$ and $273\,\mathrm L$ and a water supply. You may fill, empty, and pour between the jugs.</p>
<ol class="sub"><li><s>(1)</s> Find the smallest positive volume $x$ that you can measure. <span class="pts">[1pt]</span></li>
<li><s>(2)</s> Can you measure $364\,\mathrm L$ or $500\,\mathrm L$? Justify each answer. <span class="pts">[2pt]</span></li></ol></prob>
<prob no="2" tags="HINT"><p>Find $d=\gcd(1071,462)$ and integers $s,t$ such that $1071s+462t=d$. <span class="pts">[2pt]</span></p></prob>

<!-- ===== 해설 (책 맨 뒤, 90번대 파일) ===== -->
<divider no="09" title="Solutions" kr="해설 · 단원별 연습문제" wk="Practice 01" lab="Solutions"><li>Practice 01 · Number Theory</li></divider>
<solhead chapter="01" wk="Practice 01" big="Solutions · Number Theory" kr="해설 01" toc="Solutions 01 · Number Theory||해설 01"></solhead>
<sol no="1"><p><s>(1)</s> $1001=273\cdot3+182$, $273=182\cdot1+91$, $182=91\cdot2$ → <span class="fa">x = 91 L</span></p>
<p><s>(2)</s> $364=4\times91$ → <b>가능</b>. $500$은 91의 배수가 아님 → <b>불가능</b>.</p></sol>
<sol no="2"><p>$1071=462\cdot2+147$, $462=147\cdot3+21$, $147=21\cdot7$이므로 $d=21$이에요. 역대입하면 $21=462-3(1071-2\cdot462)=7\cdot462-3\cdot1071$이에요. 따라서 <span class="fa">s = −3, t = 7</span>이고 $-3213+3234=21$로 검산돼요.</p></sol>
````
