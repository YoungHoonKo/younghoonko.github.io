---
title: 09. Artificial Intelligence(AI)_Pretrained Language Models (BERT, Knowledge Distillation)
description: "사전학습 언어 모델(PLM) 정리: 전이학습과 자기지도학습, ELMo에서 시작된 PLM 계보와 빈익빈 부익부, 미세 조정(DistilBERT 감정 분석 예제), Hugging Face와 AI Hub, BERT의 양방향 인코더와 세 가지 임베딩, MLM(15%, 80/10/10)과 NSP, RoBERTa(동적 마스킹, NSP 제거, 160GB), ALBERT(파라미터 공유, 임베딩 분해, SOP), BERTSUM, VideoBERT, 지식 증류의 암흑 지식과 온도. transformers로 BERT-base·large·ALBERT·DistilBERT 파라미터 수와 태스크별 출력 모양을 확인하고, MLM 마스킹과 증류 손실(T²)을 직접 구현해 본 결과, 강의 자료 정정 7곳, 느낀 점"
Author: YoungHoon Ko
date: 2026-12-01 11:50:00 +0900
categories: [University(2026-Second-Semester), Artificial Intelligence(AI)]
tags: [ai, nlp, bert]
math: true
mermaid: true
image: /assets/img/lang/ai.png
---

## 1. 강의의 학습 목표

- 전이학습(Transfer Learning)과 자기지도학습(Self-supervised Learning)이 PLM을 만드는 원리
- PLM과 다운스트림 태스크, 미세 조정(Fine-tuning)
- AI의 민주화: Hugging Face, AI Hub
- Transformer 인코더 모델 BERT의 구조와 사전학습(MLM, NSP)
- BERT 변형 모델: RoBERTa, ALBERT, BERTSUM, VideoBERT
- 지식 증류(Knowledge Distillation): 교사-학생 학습, 암흑 지식, 온도

> [08편 Transformer Deep Dive](/posts/Artificial-Intelligence%28AI%29_8/)에서 인코더와 디코더를 블록 단위로 따라갔다. 이번 편은 그중 **인코더만 떼어 내 대규모로 미리 학습한 모델(BERT)** 과, 그 큰 모델을 작게 만드는 방법(지식 증류)이다. 파라미터 수와 온도 효과는 `transformers`로 모델을 무작위 초기화해 직접 세고 계산했다. 강의에 없는 내용은 "(보충)"으로 표시.
{: .prompt-info }

---

## 2. 전이학습과 자기지도학습

### 공통 특징을 재사용한다

이미지는 서로 다른 데이터셋이라도 선, 모서리, 질감 같은 공통 특징이 있다. 언어도 마찬가지로 "나는 너를 사랑해", "나는 농구를 하고 싶어"처럼 다른 문장이라도 **단어 의미, 구문, 문장 구조**는 공통이다.

**전이학습**: 한 태스크에서 학습한 지식을 관련 태스크에 재사용해 성능을 높이는 방법. 모델을 백본 $$\phi$$와 출력층 $$\psi$$로 나누면 $$\theta = \{\phi, \psi\}$$이고, 큰 데이터셋에서 학습한 $$\phi$$를 가져와 타깃 데이터셋에 맞게 $$\psi$$(FC + Softmax)를 붙인다.

| 전이학습 방법 | 내용 |
| --- | --- |
| 전체 학습 | 사전학습 가중치를 시드로 불러와 평소처럼 전부 학습 |
| 고정(Freeze) | 불러온 가중치는 고정, 새로 붙인 부분만 학습 |
| 학습률 차등 | 불러온 부분은 작게, 새 부분은 크게 |

### 자기지도학습

| 방식 | 데이터 | 한계 |
| --- | --- | --- |
| 지도학습 | $$D = \{(x_i, y_i)\}$$, 레이블 있음 | 대규모 레이블 데이터가 필요 |
| 비지도학습 | $$D = \{x_i\}$$, 레이블 없음 | 상용 수준 달성이 어려움 |
| **자기지도학습** | 레이블 없음, 데이터 일부를 레이블로 사용 | |

자연어는 인터넷 어디에나 있지만 레이블이 없다. 그래서 **문장의 일부 토큰을 가리고 그걸 맞히게** 하면 레이블 없는 데이터로 지도학습을 할 수 있다. "파이토치 한국어 ____에 오신 것을 환영합니다!"처럼. 덕분에 초대규모 학습이 가능해졌고, 그렇게 얻은 좋은 가중치가 **PLM(사전학습 언어 모델)** 이다.

### PLM의 그림자

- 새로운 알고리즘이 아니라 **규모 확장(Scale-up)**
- 환경 문제(전력)
- **빈익빈 부익부**: 강의 자료 기준 ELMo(2018) 0.094B → BERT 0.34B → GPT-3 175B → DeepSeek-V3 671B로 모델이 커졌고, 데이터센터 GPU 한 장이 수만 달러다. 개인·연구실 GPU는 한 장에 최대 약 1.5만 달러
- 실세계 지식을 배우는 게 아니라 인간의 행동을 모방할 뿐

### ELMo: PLM의 서막

Word2Vec 같은 **고정 임베딩**은 "Apple"이 회사든 과일이든 같은 벡터다. ELMo(2018)는 양방향 LSTM 언어 모델로 **문맥에 따라 다른 임베딩**을 만들었다. 질의응답, 개체명 인식 등 6개 태스크에서 성능을 올렸지만, 태스크마다 추가 모델이 필요했고 순방향과 역방향을 따로 학습해 이어 붙이는 방식이라 진짜 양방향은 아니었다. Transformer 인코더가 나오면서 쓰이지 않게 됐지만 PLM 접근법을 연 논문이다.

---

## 3. 미세 조정과 AI의 민주화

미세 조정은 업그레이드(새 부품 장착)가 아니라 **조정**에 가깝다. PLM은 감정 분석용으로 학습되지 않았지만 언어에 숨은 의미를 알고 있으니, 작은 감정 데이터로 조금만 더 학습하면 된다.

강의의 예제는 DistilBERT를 IMDB 영화 리뷰 1,000개로 1 에폭 미세 조정한다.

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification, Trainer, TrainingArguments
from datasets import load_dataset

checkpoint = "distilbert/distilbert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(checkpoint)
dataset = load_dataset("imdb")                       # 0 = negative, 1 = positive
train_data = dataset["train"].shuffle(seed=42).select(range(1000))
train_data = train_data.map(lambda b: tokenizer(b["text"], truncation=True, max_length=256), batched=True)

model = AutoModelForSequenceClassification.from_pretrained(checkpoint, num_labels=2)
args = TrainingArguments(output_dir="./sentiment", learning_rate=2e-5,
                         per_device_train_batch_size=8, num_train_epochs=1, report_to="none")
Trainer(model=model, args=args, train_dataset=train_data, processing_class=tokenizer).train()
```

- `from_pretrained`로 사전학습 본체를 불러오고, `num_labels=2`로 분류 헤드만 새로 붙는다
- 학습률 2e-5처럼 **아주 작게** 주는 것이 미세 조정의 특징이다. 이미 잘 학습된 가중치를 크게 흔들지 않기 위해서다

큰 기업만 좋은 모델을 갖는 문제의 대안이 **Hugging Face**(모델, 데이터셋, 코드를 공개하는 플랫폼)와 국내의 **AI Hub**(한국지능정보사회진흥원이 운영하는 학습용 데이터 저장소)다.

---

## 4. BERT

### 오토인코딩 vs 자기회귀

| | BERT 계열 | GPT 계열 |
| --- | --- | --- |
| Transformer에서 | 인코더만 | 디코더만 |
| 방식 | 오토인코딩, **양방향** | 자기회귀, 왼쪽에서 오른쪽 |
| 잘하는 것 | 이해(NLU): 분류, 추론, 질의응답, 개체명 인식 | 생성 |

"Apple은 경쟁사가 따라 할 수 없는 것이다"와 "Apple은 내가 즐겨 먹는 것이다"에서 Apple의 뜻은 **뒤에 오는 말**을 봐야 정해진다. 양방향으로 보는 BERT가 더 의미 있는 표현을 만든다.

### 입력 임베딩 세 가지

```text
[CLS] my dog is cute [SEP] he likes play ##ing [SEP]
```

| 임베딩 | 역할 |
| --- | --- |
| 토큰 임베딩 | 단어(WordPiece 토큰) 벡터 |
| 세그먼트 임베딩 | 첫 문장(A)인지 둘째 문장(B)인지 |
| 위치 임베딩 | 몇 번째 토큰인지 |

세 벡터를 **더해서** 인코더에 넣는다. `[CLS]`는 맨 앞, `[SEP]`는 문장 경계에 넣는다. "playing"이 `play`와 `##ing`으로 나뉜 것은 04편에서 본 WordPiece 토큰화다.

### BERT-base와 BERT-large (보충)

| | 층 수 L | 은닉 크기 H | head 수 A | 파라미터 |
| --- | --- | --- | --- | --- |
| BERT-base | 12 | 768 | 12 | 약 1억 1천만 (직접 세면 109,482,240) |
| BERT-large | 24 | 1,024 | 16 | 약 3억 4천만 (직접 세면 335,141,888) |

강의 그래프의 "BERT (2018) 0.34B"는 large 기준이다. head 하나의 차원은 base가 768 / 12 = 64, large가 1,024 / 16 = 64로 같다. 08편의 바닐라 Transformer(512 / 8 = 64)와도 같은 크기다.

> **(중요!!)** 강의 자료에는 위치 임베딩이 "토큰 위치에 삼각함수 적용"이라고 되어 있지만, BERT는 08편의 sin/cos 고정 인코딩이 아니라 **학습되는 위치 임베딩**(512 × 768 행렬)을 쓴다. `BertModel`을 만들어 보면 `position_embeddings.weight`가 (512, 768) 크기의 학습 파라미터다. 그래서 BERT는 512 토큰보다 긴 입력을 받을 수 없다.
{: .prompt-warning }

### 사전학습 1: MLM (Masked Language Model)

다음 단어를 맞히는 게 아니라 **가린 자리의 단어**를 맞힌다. 앞뒤를 모두 볼 수 있어서 양방향 학습이 된다.

1. 전체 토큰의 **15%** 를 예측 대상으로 고르고
2. 그중 **80%** 는 `[MASK]`로 가리고
3. **10%** 는 아무 단어로 바꾸고
4. **10%** 는 그대로 둔다

```python
def mask_tokens(ids, vocab_size, mask_id=103, p=0.15, special=(101, 102)):
    labels = ids.clone(); ids = ids.clone()
    prob = torch.full(ids.shape, p)
    for s in special:
        prob[ids == s] = 0                          # [CLS], [SEP]은 가리지 않음
    sel = torch.bernoulli(prob).bool()              # 15% 선택
    labels[~sel] = -100                             # 선택 안 된 자리는 손실 계산 제외
    rep = torch.bernoulli(torch.full(ids.shape, 0.8)).bool() & sel
    ids[rep] = mask_id                              # 그중 80% → [MASK]
    rnd = torch.bernoulli(torch.full(ids.shape, 0.5)).bool() & sel & ~rep
    ids[rnd] = torch.randint(vocab_size, ids.shape)[rnd]   # 남은 20%의 절반 → 랜덤
    return ids, labels                              # 나머지 10%는 그대로
```

128토큰 문장 200개에 적용해 보니 선택 비율 14.6%(특수 토큰 2개를 빼서 15%보다 조금 낮음), 선택된 것 중 `[MASK]` 80.5%, 그대로 9.5%였다. `labels`에 -100을 넣는 것은 PyTorch `CrossEntropyLoss`의 `ignore_index` 기본값이라서, **선택된 15%에서만 손실을 계산**하게 된다. 나머지 85%는 입력으로만 쓰인다.

왜 다 `[MASK]`로 가리지 않을까? 미세 조정과 실제 사용할 때는 `[MASK]`가 절대 나오지 않는다. 학습 때만 보던 토큰에 의존하지 않도록, 일부는 바꾸거나 그대로 둬서 **모든 토큰의 표현을 신경 쓰게** 만든다. 전체 기준으로 보면 12%가 `[MASK]`, 1.5%가 랜덤, 1.5%가 그대로다(10만 토큰으로 시뮬레이션해도 0.118, 0.016, 0.016).

### 사전학습 2: NSP (Next Sentence Prediction)

```text
[CLS] 문장1 [SEP] 문장2 [SEP]   → 1 (실제로 이어지는 문장)
[CLS] 문장1 [SEP] 문장k [SEP]   → 0 (무작위 문장)
```

질의응답과 텍스트 함의처럼 **문장 사이 관계**가 필요한 태스크를 위해 `[CLS]` 위치의 출력으로 이어지는지 맞힌다. 하지만 뒤에 나온 RoBERTa 실험에서 성능 향상이 미미하다고 밝혀져 제거된다.

### 다운스트림 태스크별 출력 (보충)

강의 41쪽의 네 가지 태스크는 같은 BERT 본체에 **출력층만 다르게** 붙인다. 토큰 10개짜리 입력을 무작위 초기화한 모델에 넣어 출력 모양을 확인했다.

| 태스크 | `transformers` 클래스 | 쓰는 출력 | 출력 모양 |
| --- | --- | --- | --- |
| 텍스트 분류, 언어 추론 | `BertForSequenceClassification` | `[CLS]` 벡터 하나 | (1, 레이블 수) = (1, 3) |
| 개체명 인식 | `BertForTokenClassification` | **모든 토큰** 벡터 | (1, 10, 3) |
| 질의응답 | `BertForQuestionAnswering` | 모든 토큰 → 시작, 끝 점수 | (1, 10), (1, 10) |
| 사전학습 MLM | `BertForMaskedLM` | 모든 토큰 → 단어 사전 | (1, 10, 30,522) |

```python
from transformers import BertConfig, BertForSequenceClassification
m = BertForSequenceClassification(BertConfig(num_labels=3)).eval()
print(m(input_ids=ids).logits.shape)     # torch.Size([1, 3])
```

질의응답은 정답을 **생성하지 않고**, 지문 안에서 답이 시작하는 토큰과 끝나는 토큰의 위치를 고른다. BERT가 "NLU 전용, 생성 태스크 없음"(35쪽)인 이유가 출력 모양에서도 보인다.

---

## 5. BERT 변형 모델

### RoBERTa: 덜 학습됐을 뿐이다

BERT는 최적화가 덜 된 **과소적합** 상태였다는 것이 RoBERTa의 결론이다.

| | BERT | RoBERTa |
| --- | --- | --- |
| 마스킹 | 정적 (한 번 가린 것을 모든 에폭에 사용) | **동적** (문장을 10개 복사해 다르게 마스킹) |
| NSP | 사용 | **제거** (없을 때 더 좋음) |
| 데이터 | 16GB (책 말뭉치 + 위키백과) | **160GB** (+ CC-News, OpenWebText 등) |
| 배치 | 256, 100만 스텝 | 8,000, 30만 스텝 |
| 토크나이저 | WordPiece | BBPE (바이트 수준 BPE) |

수많은 변종이 나왔지만 결국 BERT와 RoBERTa가 살아남았고, Hugging Face에서 둘 다 써 보고 좋은 쪽을 고르면 된다. 한국어는 KLUE 데이터셋으로 학습한 모델이 있다.

### ALBERT: 성능은 유지하고 작게

| 기법 | 내용 |
| --- | --- |
| 계층 간 파라미터 공유 | 12개 인코더 층이 구조가 같으니 **파라미터를 하나만 두고 재사용**. 정규화 효과도 있음 |
| 임베딩 분해 | 30,000 × 768을 30,000 × 128과 128 × 768로 나눔 |
| SOP (Sentence Order Prediction) | NSP 대신 **같은 문서의 두 문장 순서**가 맞는지 예측. 다른 문서 문장을 고르는 NSP는 주제만 봐도 풀려서 너무 쉬웠음 |

임베딩 분해의 효과:

$$30{,}000 \times 768 = 23{,}040{,}000 \quad \text{vs.} \quad 30{,}000 \times 128 + 128 \times 768 = 3{,}840{,}000 + 98{,}304 = 3{,}938{,}304$$

약 1/6이 된다. (보충) 실제로 `transformers`로 같은 크기(12층, 768차원, 임베딩 128)의 모델을 무작위로 만들어 세어 보니

```python
from transformers import BertConfig, BertModel, AlbertConfig, AlbertModel, DistilBertConfig, DistilBertModel
n = lambda m: sum(p.numel() for p in m.parameters())
print(n(BertModel(BertConfig())))                                    # 109,482,240
print(n(AlbertModel(AlbertConfig(vocab_size=30522, embedding_size=128, hidden_size=768,
                                 num_hidden_layers=12, num_attention_heads=12,
                                 intermediate_size=3072))))          # 11,750,400
print(n(DistilBertModel(DistilBertConfig())))                        # 66,362,880
```

BERT-base 약 1억 1천만 개(강의의 "1억 1천만"과 일치), ALBERT는 약 1,200만 개로 **1/9 정도**다. 다만 강의 요약대로, 층을 12번 반복해 계산하는 건 같아서 **계산량은 줄지 않는다.** 메모리는 줄지만 속도는 그대로다.

### BERTSUM과 VideoBERT

| 모델 | 아이디어 |
| --- | --- |
| BERTSUM | 문장을 이해한다면 요약도 가능. **추출 요약**(문장마다 요약에 넣을 확률)과 **생성 요약**(사전학습 인코더 + 새 6층 디코더). 생성 요약은 인코더 학습률 0.002, 디코더 0.2로 다르게 줌 |
| VideoBERT | 요리 영상의 음성을 ASR로 텍스트 토큰, 영상을 20 FPS로 뽑아 1.5초 단위 시각 토큰으로 만들어 `[CLS] 텍스트 [>] 영상 [SEP]`로 결합. MLM과 함께 NSP 대신 **언어-시각 정렬 예측** |

BERTSUM의 학습률 차등은 2절의 "전이학습 방법 3: 학습률 차등"이 실제로 쓰인 예다.

---

## 6. 지식 증류 (Knowledge Distillation)

분별 증류가 끓는점 차이로 혼합물에서 필요한 성분만 뽑듯, **크고 무거운 교사 모델에서 필요한 지식만 작은 학생 모델로** 옮긴다(교사-학생 학습).

### 암흑 지식

"I completed writing my ___"에 교사가 Homework 0.997, Book 0.002, Assignment 0.001, Cake 0.000, Car 0.000을 냈다고 하자. 정답만 보면 "Homework" 하나지만, **Book과 Assignment가 Cake, Car보다 관련 있다**는 정보도 확률에 숨어 있다. 이것이 **암흑 지식(Dark Knowledge)** 이다.

문제는 좋은 모델일수록 정답에 확률이 몰려 나머지가 거의 0이라는 점이다. 분포의 **엔트로피가 너무 낮아서** 학생이 배울 게 없다.

$$I(x) = -\log_b p(x), \qquad H(X) = E[I(X)] = -\sum_{i=1}^{n} p(x_i)\log_b p(x_i)$$

### 온도 (Temperature)

$$p_i = \frac{\exp(z_i / T)}{\sum_{j=1}^{n}\exp(z_j / T)}$$

$$T = 1$$이면 보통 softmax이고, $$T$$가 커질수록 분포가 평평해져(엔트로피 증가) 암흑 지식이 드러난다. 강의 예와 비슷한 예시 로짓으로 직접 계산해 봤다.

![temperature](/assets/img/ai/plm/temperature.png)
_예시 로짓 (9, 1, 3, 2.5, 0.5)에 온도를 적용한 결과. T = 1에서는 Homework가 0.995라 나머지가 안 보이지만, T = 5에서는 Book(0.15)과 Assignment(0.14)가 Cake(0.10), Car(0.09)보다 높다는 순서가 드러난다_

| T | Homework | Book | Assignment | Cake | Car | 엔트로피 (bits) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.995 | 0.002 | 0.001 | 0.000 | 0.000 | 0.05 |
| 2 | 0.892 | 0.044 | 0.035 | 0.016 | 0.013 | 0.69 |
| 5 | 0.511 | 0.154 | 0.139 | 0.103 | 0.093 | 1.96 |
| 10 | 0.339 | 0.186 | 0.177 | 0.152 | 0.145 | 2.24 |

로짓 값은 내가 정한 예시라서 숫자 자체보다는 **순서가 유지된 채 평평해진다**는 점이 핵심이다.

### 학생 학습

```mermaid
flowchart LR
    X["입력"] --> T["교사 (고정)<br/>softmax(z/T)"]
    X --> S["학생 (학습)<br/>softmax(z/T), softmax(z)"]
    T -- "부드러운 확률" --> L1["증류 손실"]
    S --> L1
    Y["정답 레이블"] --> L2["학생 손실"]
    S --> L2
    L1 --> L["L = α·증류 손실 + β·학생 손실"]
    L2 --> L
```

교사는 고정(Freeze)하고 학생만 학습한다. 학생은 교사의 부드러운 확률을 따라가는 **증류 손실**과 실제 정답을 맞히는 **학생 손실**을 함께 줄인다. $$\alpha$$, $$\beta$$는 하이퍼파라미터다.

### 증류 손실 코드 (보충)

```python
import torch.nn.functional as F

def kd_loss(s_logits, t_logits, y, T=4.0, alpha=0.5):
    soft = F.kl_div(F.log_softmax(s_logits / T, -1),
                    F.softmax(t_logits / T, -1), reduction="batchmean") * T * T   # 증류 손실
    hard = F.cross_entropy(s_logits, y)                                           # 학생 손실
    return alpha * soft + (1 - alpha) * hard
```

- 증류 손실은 교사와 학생의 **온도 적용 분포 사이 KL 발산**이다
- $$T^2$$를 곱하는 이유: 온도로 나누면 기울기가 $$1/T^2$$만큼 작아지므로, 학생 손실과 크기를 맞추려고 다시 곱한다 (Hinton et al., 2015)
- 강의 식의 $$\beta$$를 여기서는 $$1 - \alpha$$로 두었다

교사 로짓 (9, 1, 3, 2.5, 0.5)에 대해 **둘 다 정답(Homework)을 맞히는** 두 학생을 비교했다.

| 학생 로짓 | 학생 손실 | 증류 손실 (T = 4) |
| --- | --- | --- |
| A: (5, 0.5, 2, 1.8, 0.3), Book과 Assignment를 Cake, Car보다 높게 | 0.105 | **1.393** |
| B: (5, 2, 0.3, 0.5, 1.8), Cake와 Car를 더 높게 | 0.105 | **1.997** |

정답만 보는 학생 손실은 둘이 같지만, 증류 손실은 교사의 암흑 지식(어떤 오답이 더 그럴듯한가)을 따른 A가 더 작다. 학생이 **정답 너머의 관계까지** 배우게 하는 장치가 이 항이다.

대표 결과가 3절 예제에서 쓴 **DistilBERT**다. 강의 자료 기준 BERT-base 대비 성능 97% 유지, 추론 60% 빠름, 크기 40% 감소. 위에서 직접 센 파라미터도 6,636만 / 1억 948만 = **0.606**으로 약 40% 작았다(층 수를 12에서 6으로 줄인 구조).

---

### 강의 자료에서 정정한 부분 정리

| 위치 | 강의 자료 | 정정 | 이유 |
| --- | --- | --- | --- |
| 36쪽 | 위치 임베딩: 토큰 위치에 **삼각함수** 적용 | **학습되는** 위치 임베딩 (512 × 768) | sin/cos는 원래 Transformer 방식. BERT는 위치마다 벡터를 학습함 |
| 43쪽 | RoBERTa 논문 [Devlin et al., 2019] | Liu et al., 2019 | Devlin은 BERT 논문의 1저자 |
| 46쪽 | RoBERT: BBPE 토크나이저 | RoBERTa | 오타 |
| 50쪽 | 성능을 **위지**하면서 | 유지하면서 | 오타 |
| 52쪽 | 786 차원, #params = 128 × 768 = **93,304** | 768 차원, **98,304** | 오타. 합계 3,938,304는 98,304로 계산해야 맞음 |
| 70쪽 | $$H(X) = \sum p(x_i)\log_b p(x_i)$$ | $$H(X) = -\sum p(x_i)\log_b p(x_i)$$ | 부호 누락. 바로 위 정보량 $$I(x) = -\log_b p(x)$$의 기댓값이므로 음수 부호가 있어야 엔트로피가 0 이상 |
| 71쪽 | 정답을 제외하면 별다른 정보가 없다 (**엔트로피가 너무 높다**) | 엔트로피가 너무 **낮다** | 같은 슬라이드 위쪽은 "엔트로피가 너무 낮아짐". 한쪽에 몰린 분포는 엔트로피가 낮다 |

---

## 7. 느낀 점

- BERT가 대단한 새 구조라고 생각했는데, 08편에서 본 **인코더를 그대로 쌓고 "가리고 맞히기"를 아주 큰 데이터로 시킨 것**이었다. 강의의 "새로운 알고리즘이 아니라 규모 확장"이라는 말이 정확했다. 대신 레이블 없이 학습할 문제를 만든 자기지도학습의 발상이 핵심이라는 걸 알았다
- RoBERTa가 "BERT는 덜 학습됐을 뿐"이라고 보여 준 게 인상적이었다. 모델 구조를 바꾸지 않고도 **데이터, 배치, 학습 시간, 마스킹 방식**만으로 성능이 오른다는 점에서, 새 구조를 찾기 전에 기존 모델을 충분히 학습시켰는지부터 의심해야 한다는 걸 배웠다
- ALBERT 파라미터를 직접 세어 보니 1/9로 줄었는데, 강의가 "계산량은 줄지 않는다"고 짚은 부분이 중요했다. **파라미터 수와 속도는 다른 문제**라서, 경량화의 목적이 메모리인지 속도인지 먼저 정해야 한다. 속도까지 줄인 쪽이 층 수를 줄인 DistilBERT다
- 지식 증류의 온도는 예시 숫자로 직접 계산하고 나서야 이해됐다. T = 1에서 0.000이던 Book과 Cake가 T = 5에서 0.15와 0.10으로 **순서가 살아난 채** 드러나는 걸 보니 "암흑 지식"이라는 이름이 와닿았다
- 위치 임베딩, 엔트로피 부호처럼 강의 자료의 작은 오류도 직접 모델을 만들어 보고 식을 따라가 보니 발견할 수 있었다

## 8. 개선 사항과 더 공부할 것

| 항목 | 내용 |
| --- | --- |
| 미세 조정 실습 | 강의 예제는 1,000개, 1 에폭이다. 이 글에서는 코드 구조만 정리했으니, 맥에서 직접 돌려 테스트셋 정확도를 재고 데이터 수(1,000 → 5,000)와 에폭에 따른 변화 비교 |
| 증류 직접 학습 | 손실 함수는 만들어 봤으니, 작은 교사(예: BERT-base 미세 조정본)와 학생(2층)을 실제로 학습시켜 T와 α에 따른 학생 정확도 비교 |
| 한국어 PLM | KLUE 데이터셋으로 학습된 한국어 BERT로 감정 분석을 해 보고 영어 모델과 토큰화 차이 비교 |
| 시험 대비 | MLM 15%와 80/10/10, RoBERTa 차이점 4가지, ALBERT 기법 3가지, 임베딩 분해 계산, 온도 softmax 식 |

---

## 9. 최종 핵심 정리

1. 전이학습은 공통 특징(단어 의미, 구문, 구조)을 학습한 가중치를 재사용하고, 자기지도학습은 데이터 일부를 레이블로 삼아 레이블 없는 대규모 데이터로 학습한다. 둘을 합친 결과가 PLM이다
2. 미세 조정은 PLM에 작은 태스크 데이터로 작은 학습률(예: 2e-5)을 주어 조정하는 것이다. Hugging Face와 AI Hub가 AI의 민주화를 돕는다
3. BERT는 Transformer 인코더만 쌓은 양방향 모델로 NLU 전용이며, 입력은 토큰, 세그먼트, 학습되는 위치 임베딩의 합이다
4. MLM은 토큰 15%를 골라 80% [MASK], 10% 랜덤, 10% 유지로 바꿔 맞히고, NSP는 [CLS]로 두 문장이 이어지는지 맞힌다
5. RoBERTa는 동적 마스킹, NSP 제거, 160GB 데이터, 큰 배치로 BERT가 과소적합이었음을 보였다
6. ALBERT는 층 간 파라미터 공유, 임베딩 분해(2,304만 → 394만), SOP로 파라미터를 약 1/9로 줄였지만 계산량은 그대로다
7. 지식 증류는 교사의 확률에 숨은 암흑 지식을 학생이 배우게 하며, 온도 T로 softmax를 평평하게 만들어 엔트로피를 높인다
8. 학생 손실은 α·증류 손실 + β·학생 손실이고, DistilBERT는 BERT 대비 성능 97%, 속도 60% 향상, 크기 40% 감소다

---

End.
