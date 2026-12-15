import html
import json
import os
import re

import streamlit as st
from groq import Groq


MODEL_NAME = "openai/gpt-oss-20b"
DEFAULT_ARTICLE = """Taiwan Semiconductor Manufacturing Company is investing in advanced chip factories
to meet the growing demand for artificial intelligence hardware. The newest plants
use smaller process nodes, which can place more transistors on each chip while
reducing power consumption. Engineers are also improving chip packaging so that
processors and high-bandwidth memory can communicate more quickly. These advances
could make data centers faster and more energy-efficient, but manufacturers still
need to manage high production costs and complex supply chains."""

REQUIRED_FIELDS = (
    "word",
    "phonetics",
    "chinese_meaning",
    "example_sentence",
    "sentence_translation",
)
QUIZ_OPTION_KEYS = ("A", "B", "C", "D")


st.set_page_config(
    page_title="AI 科技英文單字分析器",
    page_icon="💡",
    layout="wide",
    initial_sidebar_state="expanded",
)

st.markdown(
    """
    <style>
    .stApp {
        background: #f7f9fc;
    }
    .main .block-container {
        max-width: 1180px;
        padding: 2.4rem 2rem 4rem;
    }
    [data-testid="stSidebar"] {
        background: #eef5fb;
        border-right: 1px solid #dce8f2;
    }
    .intro-panel {
        background: linear-gradient(135deg, #eaf5ff 0%, #f8fbff 100%);
        border: 1px solid #cfe5f7;
        border-left: 5px solid #3b82c4;
        border-radius: 16px;
        color: #315a7d;
        line-height: 1.7;
        margin: 0.4rem 0 2rem;
        padding: 1rem 1.35rem;
    }
    .sidebar-heading {
        color: #102a43;
        font-size: 1.15rem;
        font-weight: 800;
        margin: 0.5rem 0 1.2rem;
    }
    .sidebar-model {
        background: white;
        border: 1px solid #d7e5f0;
        border-radius: 10px;
        color: #315a7d;
        font-family: monospace;
        font-size: 0.82rem;
        margin: 0.4rem 0 1rem;
        overflow-wrap: anywhere;
        padding: 0.65rem 0.75rem;
    }
    .section-label {
        color: #102a43;
        font-size: 1.25rem;
        font-weight: 700;
        margin: 1.3rem 0 0.6rem;
    }
    .word-card {
        background: linear-gradient(160deg, #ffffff 0%, #f9fcff 100%);
        border: 1px solid #dbe8f2;
        border-radius: 20px;
        min-height: 320px;
        margin-bottom: 1rem;
        padding: 1.45rem 1.55rem;
        box-shadow: 0 12px 28px rgba(16, 42, 67, 0.09);
        transition: box-shadow 0.2s ease, transform 0.2s ease;
    }
    .word-card:hover {
        box-shadow: 0 16px 34px rgba(16, 42, 67, 0.14);
        transform: translateY(-2px);
    }
    .word-number {
        color: #3b82c4;
        font-size: 0.78rem;
        font-weight: 800;
        letter-spacing: 0.12em;
        text-transform: uppercase;
    }
    .word-title {
        color: #102a43;
        font-size: 1.7rem;
        font-weight: 800;
        line-height: 1.2;
        margin: 0.35rem 0 0.6rem;
    }
    .word-title-row {
        align-items: center;
        display: flex;
        flex-wrap: wrap;
        gap: 0.7rem;
    }
    .speak-button {
        background: #eff6ff;
        border: 1px solid #bfdbfe;
        border-radius: 999px;
        color: #1d4ed8;
        cursor: pointer;
        font-size: 0.82rem;
        font-weight: 700;
        padding: 0.45rem 0.8rem;
        transition: background 0.2s ease, border-color 0.2s ease;
    }
    .speak-button:hover {
        background: #dbeafe;
        border-color: #60a5fa;
    }
    .phonetics {
        color: #b45309;
        font-family: Georgia, serif;
        font-size: 1.1rem;
        font-weight: 700;
        margin-bottom: 1.15rem;
    }
    .phonetics-label {
        color: #8a5a14;
        font-family: inherit;
        font-size: 0.76rem;
        font-weight: 800;
        letter-spacing: 0.03em;
        margin-right: 0.35rem;
    }
    .detail-label {
        color: #526f88;
        font-size: 0.76rem;
        font-weight: 800;
        letter-spacing: 0.06em;
        margin-top: 0.8rem;
        text-transform: uppercase;
    }
    .detail-text {
        color: #243b53;
        font-size: 0.97rem;
        line-height: 1.55;
        margin-top: 0.15rem;
    }
    .sidebar-caption {
        color: #5d7890;
        font-size: 0.82rem;
        line-height: 1.5;
    }
    .empty-state {
        background: #edf6ff;
        border: 1px dashed #9ec9eb;
        border-radius: 16px;
        color: #315a7d;
        padding: 1.3rem 1.5rem;
        text-align: center;
    }
    .quiz-intro {
        color: #52708b;
        line-height: 1.6;
        margin: -0.1rem 0 1rem;
    }
    .quiz-card {
        background: linear-gradient(160deg, #fffdf8 0%, #ffffff 100%);
        border: 1px solid #eadfca;
        border-radius: 18px;
        box-shadow: 0 8px 20px rgba(91, 72, 37, 0.07);
        margin: 1rem 0 0.45rem;
        padding: 1.15rem 1.3rem;
    }
    .quiz-number {
        color: #b45309;
        font-size: 0.75rem;
        font-weight: 800;
        letter-spacing: 0.12em;
        text-transform: uppercase;
    }
    .quiz-question {
        color: #243b53;
        font-size: 1.08rem;
        font-weight: 700;
        line-height: 1.55;
        margin-top: 0.35rem;
    }
    /* Keep quiz choices readable on the light quiz background. */
    div[data-testid="stRadio"] label,
    div[data-testid="stRadio"] label p,
    div[data-testid="stRadio"] label span,
    div[data-testid="stRadio"] [data-testid="stMarkdownContainer"],
    div[data-testid="stRadio"] [data-testid="stMarkdownContainer"] p,
    div[data-testid="stRadio"] [role="radiogroup"] label,
    div[data-testid="stRadio"] [role="radiogroup"] label p {
        color: #1E293B !important;
        opacity: 1 !important;
        visibility: visible !important;
    }
    div[data-testid="stRadio"] [role="radiogroup"] label {
        align-items: flex-start;
        line-height: 1.5;
        min-height: 2rem;
        padding: 0.25rem 0;
    }
    div[data-testid="stRadio"] [role="radiogroup"] label p {
        color: #1E293B !important;
        font-size: 0.98rem;
        margin: 0;
        overflow-wrap: anywhere;
        white-space: normal;
    }
    .quiz-feedback {
        border-radius: 12px;
        line-height: 1.6;
        margin: 0.4rem 0 1rem;
        padding: 0.85rem 1rem;
    }
    .quiz-feedback.correct {
        background: #ecfdf3;
        border: 1px solid #a7e3bf;
        color: #17643a;
    }
    .quiz-feedback.incorrect {
        background: #fff1f2;
        border: 1px solid #fecdd3;
        color: #9f1239;
    }
    @media (max-width: 700px) {
        .main .block-container {
            padding: 1.4rem 1rem 3rem;
        }
        .word-card {
            min-height: 0;
        }
    }
    </style>
    """,
    unsafe_allow_html=True,
)


with st.sidebar:
    st.markdown(
        '<div class="sidebar-heading">系統狀態</div>',
        unsafe_allow_html=True,
    )
    st.markdown("**使用模型**")
    st.markdown(
        f'<div class="sidebar-model">{html.escape(MODEL_NAME)}</div>',
        unsafe_allow_html=True,
    )
    if os.environ.get("GROQ_API_KEY"):
        st.success("API 連線狀態：OK")
    else:
        st.error("API 連線狀態：未設定")
    st.markdown(
        '<div class="sidebar-caption">API Key 僅在伺服器端使用，不會顯示在頁面上。實際連線會在開始分析時驗證。</div>',
        unsafe_allow_html=True,
    )
    st.divider()
    st.markdown("**使用方式**")
    st.markdown(
        '<div class="sidebar-caption">貼上英文文章，按下開始分析，AI 會整理 5 個核心科技單字。</div>',
        unsafe_allow_html=True,
    )


def build_prompt(article: str) -> str:
    return f"""
請閱讀以下半導體／科技英文文章，自動挑選出剛好 5 個最重要的核心單字或片語。
每個項目都必須包含：
1. KK 音標
2. 中文釋義
3. 一組自然、實用的英文例句
4. 該例句的中文翻譯
請保持內容精簡：英文例句不超過 15 個英文單字，例句中文翻譯不超過 15 個中文詞。

請只回傳合法 JSON，不要加入 Markdown、思考過程或說明文字。
JSON 格式必須完全符合：
{{
  "words": [
    {{
      "word": "英文單字或片語",
      "phonetics": "KK 音標",
      "chinese_meaning": "中文釋義",
      "example_sentence": "英文例句",
      "sentence_translation": "例句中文翻譯"
    }}
  ]
}}
陣列中必須剛好有 5 個物件，且每個物件的 5 個欄位都不可為空。

文章：
{article}
"""


def build_quiz_prompt(article: str, words: list[dict[str, str]]) -> str:
    word_names = ", ".join(str(word["word"]) for word in words)
    return f"""
請根據以下半導體／科技英文文章與核心單字，生成剛好 3 題英文單字理解選擇題。
每題必須有英文題目、A/B/C/D 四個選項、正確答案字母與中文解析。
題目與選項請保持精簡，且只能根據文章內容與核心單字出題。
請只回傳合法 JSON，不要加入 Markdown、思考過程或說明文字。
JSON 格式必須完全符合：
{{
  "quiz": [
    {{
      "question": "英文單字理解題目",
      "options": {{
        "A": "選項 A",
        "B": "選項 B",
        "C": "選項 C",
        "D": "選項 D"
      }},
      "correct_answer": "A",
      "explanation": "中文解析"
    }}
  ]
}}
quiz 陣列必須剛好有 3 題，每題都必須有四個不為空的選項，correct_answer 只能是 A、B、C 或 D。

文章：
{article}

核心單字：
{word_names}
"""


def parse_json_content(raw_content: str) -> dict[str, object]:
    clean_content = re.sub(
        r"<think>.*?</think>", "", raw_content, flags=re.DOTALL
    ).strip()
    clean_content = re.sub(r"^```(?:json)?\s*|\s*```$", "", clean_content).strip()

    try:
        result = json.loads(clean_content)
    except json.JSONDecodeError as error:
        raise ValueError("AI 回傳的內容不是合法 JSON，請再試一次。") from error

    if not isinstance(result, dict):
        raise ValueError("AI 回傳的 JSON 格式不正確，請再試一次。")
    return result


def parse_words(raw_content: str) -> list[dict[str, str]]:
    result = parse_json_content(raw_content)
    words = result.get("words")
    if not isinstance(words, list) or len(words) != 5:
        raise ValueError("AI 回傳的重點單字不是剛好 5 個，請再試一次。")

    for index, word_data in enumerate(words, start=1):
        if not isinstance(word_data, dict) or any(
            not str(word_data.get(field, "")).strip() for field in REQUIRED_FIELDS
        ):
            raise ValueError(f"第 {index} 個單字的學習資訊不完整，請再試一次。")

    return words


def parse_quiz(raw_content: str) -> list[dict[str, object]]:
    result = parse_json_content(raw_content)
    quiz = result.get("quiz")
    if not isinstance(quiz, list) or len(quiz) != 3:
        raise ValueError("AI 回傳的測驗題目不是剛好 3 題，請再試一次。")

    for index, question in enumerate(quiz, start=1):
        if not isinstance(question, dict):
            raise ValueError(f"第 {index} 題測驗格式不完整，請再試一次。")

        question_text = str(question.get("question", "")).strip()
        explanation = str(question.get("explanation", "")).strip()
        options = question.get("options")
        correct_answer = str(question.get("correct_answer", "")).strip().upper()

        if (
            not question_text
            or not explanation
            or not isinstance(options, dict)
            or set(options) != set(QUIZ_OPTION_KEYS)
            or any(not str(options.get(key, "")).strip() for key in QUIZ_OPTION_KEYS)
            or correct_answer not in QUIZ_OPTION_KEYS
        ):
            raise ValueError(f"第 {index} 題測驗格式不完整，請再試一次。")

    return quiz


def analyze_article(
    article: str,
) -> tuple[list[dict[str, str]], list[dict[str, object]]]:
    api_key = os.environ.get("GROQ_API_KEY")
    if not api_key:
        raise ValueError("找不到 GROQ_API_KEY，請先在 Secrets 設定 Groq API Key。")

    client = Groq(api_key=api_key)
    word_completion = client.chat.completions.create(
        messages=[{"role": "user", "content": build_prompt(article)}],
        model=MODEL_NAME,
        max_tokens=2048,
        temperature=0.1,
        response_format={"type": "json_object"},
    )
    words = parse_words(word_completion.choices[0].message.content or "")

    quiz_completion = client.chat.completions.create(
        messages=[{"role": "user", "content": build_quiz_prompt(article, words)}],
        model=MODEL_NAME,
        max_tokens=2048,
        temperature=0.1,
        response_format={"type": "json_object"},
    )
    quiz = parse_quiz(quiz_completion.choices[0].message.content or "")
    return words, quiz


def render_word_card(index: int, word_data: dict[str, str]) -> None:
    safe = {key: html.escape(str(word_data[key])) for key in REQUIRED_FIELDS}
    st.html(
        f"""
        <style>
                :root {{
                    color-scheme: light;
                    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI",
                        sans-serif;
                }}
                html, body {{
                    background: transparent;
                    margin: 0;
                    padding: 0;
                }}
                .word-card {{
                    background: linear-gradient(160deg, #ffffff 0%, #f9fcff 100%);
                    border: 1px solid #dbe8f2;
                    border-radius: 20px;
                    box-sizing: border-box;
                    min-height: 320px;
                    padding: 1.45rem 1.55rem;
                    box-shadow: 0 12px 28px rgba(16, 42, 67, 0.09);
                }}
                .word-number {{
                    color: #3b82c4;
                    font-size: 0.78rem;
                    font-weight: 800;
                    letter-spacing: 0.12em;
                    text-transform: uppercase;
                }}
                .word-title-row {{
                    align-items: center;
                    display: flex;
                    flex-wrap: wrap;
                    gap: 0.7rem;
                }}
                .word-title {{
                    color: #102a43;
                    font-size: 1.7rem;
                    font-weight: 800;
                    line-height: 1.2;
                    margin: 0.35rem 0 0.6rem;
                }}
                .speak-button {{
                    background: #eff6ff;
                    border: 1px solid #bfdbfe;
                    border-radius: 999px;
                    color: #1d4ed8;
                    cursor: pointer;
                    font-size: 0.82rem;
                    font-weight: 700;
                    padding: 0.45rem 0.8rem;
                    transition: background 0.2s ease, border-color 0.2s ease;
                }}
                .speak-button:hover {{
                    background: #dbeafe;
                    border-color: #60a5fa;
                }}
                .phonetics {{
                    color: #b45309;
                    font-family: Georgia, serif;
                    font-size: 1.1rem;
                    font-weight: 700;
                    margin-bottom: 1.15rem;
                }}
                .phonetics-label {{
                    color: #8a5a14;
                    font-family: inherit;
                    font-size: 0.76rem;
                    font-weight: 800;
                    letter-spacing: 0.03em;
                    margin-right: 0.35rem;
                }}
                .detail-label {{
                    color: #526f88;
                    font-size: 0.76rem;
                    font-weight: 800;
                    letter-spacing: 0.06em;
                    margin-top: 0.8rem;
                    text-transform: uppercase;
                }}
                .detail-text {{
                    color: #243b53;
                    font-size: 0.97rem;
                    line-height: 1.55;
                    margin-top: 0.15rem;
                    overflow-wrap: anywhere;
                }}
        </style>
        <article class="word-card">
            <div class="word-number">Word {index:02d}</div>
            <div class="detail-label">【單字 Word】</div>
            <div class="word-title-row">
                <div class="word-title">{safe["word"]}</div>
                <button
                    id="speak-button-{index}"
                    type="button"
                    class="speak-button"
                    aria-label="聽取 {safe["word"]} 的英文發音"
                    data-word="{safe["word"]}"
                >🔊 聽發音</button>
            </div>
            <div class="phonetics">
                <span class="phonetics-label">【KK 音標 Phonetics】</span>{safe["phonetics"]}
            </div>
            <div class="detail-label">【中文釋義 Chinese Meaning】</div>
            <div class="detail-text">{safe["chinese_meaning"]}</div>
            <div class="detail-label">【英文例句 Example Sentence】</div>
            <div class="detail-text">{safe["example_sentence"]}</div>
            <div class="detail-label">【例句中譯 Sentence Translation】</div>
            <div class="detail-text">{safe["sentence_translation"]}</div>
        </article>
        <script>
            (() => {{
                const attachSpeakButton = () => {{
                    const speakButton = document.getElementById("speak-button-{index}");
                    const speechSynthesis = window.speechSynthesis;
                    const SpeechSynthesisUtterance =
                        window.SpeechSynthesisUtterance;

                    if (
                        !speakButton ||
                        !speechSynthesis ||
                        typeof SpeechSynthesisUtterance !== "function"
                    ) {{
                        return;
                    }}

                    speakButton.addEventListener("click", () => {{
                        const utterance = new SpeechSynthesisUtterance(
                            speakButton.dataset.word || ""
                        );
                        utterance.lang = "en-US";
                        speechSynthesis.cancel();
                        speechSynthesis.speak(utterance);
                    }});
                }};

                if (document.readyState === "loading") {{
                    document.addEventListener(
                        "DOMContentLoaded",
                        attachSpeakButton,
                        {{ once: true }}
                    );
                }} else {{
                    attachSpeakButton();
                }}
            }})();
        </script>
        """,
        unsafe_allow_javascript=True,
    )


def render_quiz(quiz: list[dict[str, object]]) -> None:
    st.markdown(
        '<div class="section-label">📝 課後單字理解測驗</div>',
        unsafe_allow_html=True,
    )
    st.markdown(
        '<div class="quiz-intro">請根據上方文章與單字卡片作答。完成 3 題後按下提交，即可查看分數與逐題解析。</div>',
        unsafe_allow_html=True,
    )

    for index, question in enumerate(quiz, start=1):
        question_text = html.escape(str(question["question"]))
        options = question["options"]
        if not isinstance(options, dict):
            continue

        with st.container():
            st.markdown(
                f"""
                <article class="quiz-card">
                    <div class="quiz-number">Question {index:02d}</div>
                    <div class="quiz-question">{question_text}</div>
                </article>
                """,
                unsafe_allow_html=True,
            )
            option_labels = [
                f"{key}. {str(options[key])}" for key in QUIZ_OPTION_KEYS
            ]
            st.radio(
                f"第 {index} 題答案",
                option_labels,
                index=None,
                key=f"quiz_answer_{index}",
            )

    if st.button("提交答案並查看解析", type="primary", key="submit_quiz"):
        score = 0
        for index, question in enumerate(quiz, start=1):
            selected = st.session_state.get(f"quiz_answer_{index}", "")
            selected_key = selected.split(".", 1)[0] if selected else ""
            if selected_key == str(question["correct_answer"]):
                score += 1
        st.session_state["quiz_score"] = score
        st.session_state["quiz_submitted"] = True

    if st.session_state.get("quiz_submitted"):
        score = st.session_state.get("quiz_score", 0)
        st.success(f"測驗完成！你的得分是 {score} / {len(quiz)}")

        for index, question in enumerate(quiz, start=1):
            selected = st.session_state.get(f"quiz_answer_{index}", "")
            selected_key = selected.split(".", 1)[0] if selected else ""
            correct_key = str(question["correct_answer"])
            explanation = html.escape(str(question["explanation"]))

            if selected_key == correct_key:
                feedback_class = "correct"
                feedback_title = f"✅ 第 {index} 題答對！"
            else:
                feedback_class = "incorrect"
                selected_text = selected_key or "未作答"
                feedback_title = (
                    f"❌ 第 {index} 題答錯。你的答案：{html.escape(selected_text)}；"
                    f"正確答案：{html.escape(correct_key)}"
                )

            st.markdown(
                f"""
                <div class="quiz-feedback {feedback_class}">
                    <strong>{feedback_title}</strong><br>
                    <span>解析：{explanation}</span>
                </div>
                """,
                unsafe_allow_html=True,
            )


st.title("💡 AI 科技英文單字分析器")
st.markdown(
    '<div class="intro-panel">貼上科技或半導體英文文章，按下「開始分析」，AI 會自動挑選 5 個核心單字，提供 KK 音標、中文釋義、英文例句與例句中譯；並自動生成 3 題單字理解選擇題與詳細中文解析。</div>',
    unsafe_allow_html=True,
)

st.markdown('<div class="section-label">輸入文章</div>', unsafe_allow_html=True)
article = st.text_area(
    "英文文章",
    value=DEFAULT_ARTICLE,
    height=260,
    label_visibility="collapsed",
    placeholder="請貼上科技或半導體英文文章…",
)

button_col, hint_col = st.columns([1, 3])
with button_col:
    analyze_clicked = st.button(
        "開始分析",
        type="primary",
        use_container_width=True,
    )
with hint_col:
    st.caption("AI 將自動挑選 5 個核心單字，分析通常需要幾秒鐘。")

if analyze_clicked:
    if not article.strip():
        st.warning("請先輸入一篇英文文章。")
    else:
        with st.spinner("正在分析文章並整理單字…"):
            try:
                words, quiz = analyze_article(article)
                st.session_state["words"] = words
                st.session_state["quiz"] = quiz
                st.session_state.pop("quiz_submitted", None)
                st.session_state.pop("quiz_score", None)
                for index in range(1, 4):
                    st.session_state.pop(f"quiz_answer_{index}", None)
                st.session_state.pop("analysis_error", None)
            except Exception as error:
                st.session_state.pop("words", None)
                st.session_state.pop("quiz", None)
                st.session_state.pop("quiz_submitted", None)
                st.session_state.pop("quiz_score", None)
                st.session_state["analysis_error"] = str(error)

if st.session_state.get("analysis_error"):
    st.error(st.session_state["analysis_error"])

words = st.session_state.get("words")
if words:
    st.markdown('<div class="section-label">分析結果</div>', unsafe_allow_html=True)
    st.success("分析完成！以下是這篇文章最值得掌握的 5 個核心單字。")
    for row_start in range(0, len(words), 2):
        columns = st.columns(2)
        for column, (index, word_data) in zip(
            columns, enumerate(words[row_start : row_start + 2], start=row_start + 1)
        ):
            with column:
                with st.container():
                    render_word_card(index, word_data)
    quiz = st.session_state.get("quiz")
    if quiz:
        render_quiz(quiz)
else:
    st.markdown(
        '<div class="empty-state">按下「開始分析」後，5 個核心單字會顯示在這裡。</div>',
        unsafe_allow_html=True,
    )
