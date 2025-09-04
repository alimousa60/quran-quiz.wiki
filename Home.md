Welcome to the quran-quiz wiki!
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عارض و صانع الاختبارات</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Tajawal', sans-serif;
            direction: rtl;
            background-color: #f0f2f5;
        }
        .container {
            max-width: 900px;
        }
        .quiz-card {
            background-color: #ffffff;
            border-radius: 1.5rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        .question-box {
            border-radius: 1rem;
            background-color: #f7f8fa;
            border: 1px solid #e2e8f0;
        }
        .option-button {
            transition: all 0.2s ease-in-out;
            text-align: right;
            border: 2px solid #e2e8f0;
        }
        .option-button:hover:not(.disabled) {
            transform: translateY(-2px);
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            background-color: #eff6ff;
        }
        .option-button.correct {
            background-color: #d1f1e7;
            border-color: #4CAF50;
        }
        .option-button.incorrect {
            background-color: #fce7e7;
            border-color: #F44336;
        }
        .disabled {
            cursor: not-allowed;
            opacity: 0.6;
        }
        .loading-spinner {
            border: 4px solid rgba(0, 0, 0, 0.1);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border-left-color: #fff;
            animation: spin 1s ease infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="p-6">

<div class="container mx-auto mt-10 p-6 quiz-card">
    <h1 class="text-3xl font-bold text-center text-blue-800 mb-6">عارض و صانع الاختبارات</h1>
    <p class="text-center text-gray-600 mb-8">
        استخدم الميزات الجديدة لإنشاء اختبار تلقائي أو الصق كود الاختبار يدويًا.
    </p>

    <!-- Gemini Quiz Generation Section -->
    <div class="mb-8 p-6 bg-gray-100 rounded-2xl shadow-inner">
        <h2 class="text-2xl font-bold text-center text-gray-800 mb-4">إنشاء اختبار تلقائي ✨</h2>
        <p class="text-center text-gray-600 mb-4">أدخل موضوع الاختبار (مثال: أحكام التجويد، القصص القرآنية):</p>
        <input type="text" id="topicInput" class="w-full p-3 border rounded-xl shadow-inner mb-4 text-right" placeholder="أدخل موضوعًا..." />
        <div class="flex justify-center">
            <button id="generateQuizBtn" class="flex items-center space-x-2 bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full shadow-lg transition transform hover:scale-105">
                <span id="btnText">إنشاء اختبار ✨</span>
                <div id="loadingSpinner" class="hidden loading-spinner"></div>
            </button>
        </div>
    </div>
    
    <!-- Manual Quiz Input Section -->
    <div class="mb-6">
        <h2 class="text-2xl font-bold text-center text-gray-800 mb-4">أو الصق كود الاختبار يدويًا</h2>
        <textarea id="jsonInput" rows="10" class="w-full p-4 border rounded-xl shadow-inner focus:outline-none focus:ring-2 focus:ring-blue-500 text-right"></textarea>
    </div>

    <div class="flex justify-center mb-10">
        <button id="loadQuizBtn" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full shadow-lg transition transform hover:scale-105">
            عرض الاختبار
        </button>
    </div>
    
    <div id="quizContainer">
        <!-- Quiz will be rendered here -->
    </div>

    <div id="messageBox" class="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white p-6 rounded-lg shadow-xl border-t-4 border-blue-500 hidden z-50">
        <p id="messageText" class="text-center font-bold text-lg mb-4 text-gray-800"></p>
        <button onclick="document.getElementById('messageBox').classList.add('hidden')" class="w-full bg-blue-600 text-white py-2 rounded-full">إغلاق</button>
    </div>

    <div id="studyGuideContainer" class="hidden mt-10 p-6 quiz-card">
        <h2 class="text-2xl font-bold text-center text-blue-800 mb-4">دليل الدراسة الخاص بك</h2>
        <div id="studyGuideContent" class="text-gray-800 leading-relaxed"></div>
    </div>

</div>

<script>
    document.addEventListener('DOMContentLoaded', () => {
        const loadQuizBtn = document.getElementById('loadQuizBtn');
        const generateQuizBtn = document.getElementById('generateQuizBtn');
        const topicInput = document.getElementById('topicInput');
        const jsonInput = document.getElementById('jsonInput');
        const quizContainer = document.getElementById('quizContainer');
        const messageBox = document.getElementById('messageBox');
        const messageText = document.getElementById('messageText');
        const loadingSpinner = document.getElementById('loadingSpinner');
        const btnText = document.getElementById('btnText');
        const studyGuideContainer = document.getElementById('studyGuideContainer');
        const studyGuideContent = document.getElementById('studyGuideContent');
        let answeredQuestionsData = [];

        function showMessage(message) {
            messageText.textContent = message;
            messageBox.classList.remove('hidden');
        }

        // --- Gemini API Functionality ---
        const API_URL = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=";
        const apiKey = ""; // API key is provided by the canvas environment

        async function callGeminiAPI(payload) {
            try {
                const response = await fetch(API_URL + apiKey, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    throw new Error(`HTTP error! status: ${response.status}`);
                }
                
                const result = await response.json();
                const candidate = result.candidates?.[0];
                if (candidate && candidate.content?.parts?.[0]?.text) {
                    return candidate.content.parts[0].text;
                } else {
                    throw new Error("Invalid API response format");
                }
            } catch (error) {
                console.error("API call failed:", error);
                showMessage("حدث خطأ أثناء الاتصال بالخادم. حاول مرة أخرى.");
                return null;
            }
        }

        generateQuizBtn.addEventListener('click', async () => {
            const topic = topicInput.value.trim();
            if (!topic) {
                showMessage('الرجاء إدخال موضوع الاختبار أولاً.');
                return;
            }

            // Set loading state
            generateQuizBtn.disabled = true;
            btnText.textContent = 'جاري الإنشاء...';
            loadingSpinner.classList.remove('hidden');
            jsonInput.value = '';
            quizContainer.innerHTML = '';
            studyGuideContainer.classList.add('hidden');

            const payload = {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": `بصفتك شيخًا أزهريًا متخصصًا في علوم القرآن، أنشئ اختبارًا من 10 أسئلة حول موضوع "${topic}". يجب أن يكون الاختبار بصيغة JSON. كل سؤال يجب أن يحتوي على:
                                - "question": نص السؤال.
                                - "answerOptions": مصفوفة من 4 خيارات، كل خيار له "text" و"isCorrect" (قيمة منطقية).
                                - "rationale": تفسير موجز للإجابة الصحيحة.`
                            }
                        ]
                    }
                ],
                "tools": [{ "google_search": {} }],
                "generationConfig": {
                    "responseMimeType": "application/json",
                    "responseSchema": {
                        "type": "OBJECT",
                        "properties": {
                            "questions": {
                                "type": "ARRAY",
                                "items": {
                                    "type": "OBJECT",
                                    "properties": {
                                        "question": { "type": "STRING" },
                                        "answerOptions": {
                                            "type": "ARRAY",
                                            "items": {
                                                "type": "OBJECT",
                                                "properties": {
                                                    "text": { "type": "STRING" },
                                                    "isCorrect": { "type": "BOOLEAN" }
                                                }
                                            }
                                        },
                                        "rationale": { "type": "STRING" }
                                    }
                                }
                            }
                        }
                    }
                }
            };
            
            const rawResponse = await callGeminiAPI(payload);
            
            // Reset loading state
            generateQuizBtn.disabled = false;
            btnText.textContent = 'إنشاء اختبار ✨';
            loadingSpinner.classList.add('hidden');
            
            if (rawResponse) {
                try {
                    const jsonObject = JSON.parse(rawResponse);
                    const formattedJson = JSON.stringify(jsonObject, null, 2);
                    jsonInput.value = formattedJson;
                    showMessage('تم إنشاء الاختبار بنجاح! اضغط "عرض الاختبار" للبدء.');
                } catch (e) {
                    console.error("Failed to parse JSON from API:", e);
                    showMessage('حدث خطأ في تنسيق الاختبار. الرجاء المحاولة مرة أخرى.');
                }
            }
        });

        // --- Core Quiz Rendering and Logic ---
        loadQuizBtn.addEventListener('click', () => {
            const jsonData = jsonInput.value;
            if (!jsonData) {
                showMessage('الرجاء لصق كود الاختبار أو إنشاؤه تلقائياً أولاً.');
                return;
            }

            try {
                const quizData = JSON.parse(jsonData);
                if (quizData.questions && Array.isArray(quizData.questions)) {
                    renderQuiz(quizData.questions);
                } else {
                    showMessage('صيغة كود الاختبار غير صحيحة. يرجى التأكد من أنها تحتوي على مفتاح "questions" وهو عبارة عن مصفوفة.');
                }
            } catch (e) {
                console.error("Failed to parse JSON:", e);
                showMessage('الكود الذي أدخلته ليس بصيغة JSON صحيحة. الرجاء التحقق من الأقواس والفواصل.');
            }
        });

        function renderQuiz(questions) {
            quizContainer.innerHTML = '';
            answeredQuestionsData = []; // Reset answered questions
            
            questions.forEach((q, index) => {
                const questionElement = document.createElement('div');
                questionElement.className = 'bg-white p-6 rounded-2xl shadow-lg mb-8 border border-gray-200';
                
                const questionHTML = `
                    <p class="text-lg font-bold text-gray-800 mb-4">السؤال ${index + 1}: ${q.question}</p>
                    <div class="space-y-4">
                        ${q.answerOptions.map(option => `
                            <button
                                class="option-button w-full text-right p-4 rounded-xl border-2 border-gray-300 transition-colors"
                                data-is-correct="${option.isCorrect}"
                                data-text="${option.text}"
                                data-question-index="${index}"
                            >
                                ${option.text}
                            </button>
                        `).join('')}
                    </div>
                    <div id="rationale-${index}" class="mt-4 p-4 rounded-xl bg-gray-100 text-sm text-gray-700 hidden">
                        <p class="font-bold">التفسير:</p>
                        <p>${q.rationale}</p>
                    </div>
                `;
                
                questionElement.innerHTML = questionHTML;
                quizContainer.appendChild(questionElement);

                const buttons = questionElement.querySelectorAll('.option-button');
                buttons.forEach(button => {
                    button.addEventListener('click', handleAnswerClick);
                });
            });

            // Add a "Submit Quiz" button at the end
            const submitBtn = document.createElement('div');
            submitBtn.innerHTML = `
                <div class="flex justify-center mt-8">
                    <button id="submitQuizBtn" class="bg-green-600 hover:bg-green-700 text-white font-bold py-3 px-8 rounded-full shadow-lg transition transform hover:scale-105">
                        إنهاء الاختبار وإنشاء دليل دراسي ✨
                    </button>
                </div>
            `;
            quizContainer.appendChild(submitBtn);

            document.getElementById('submitQuizBtn').addEventListener('click', async () => {
                if (answeredQuestionsData.length !== questions.length) {
                    showMessage('الرجاء الإجابة على جميع الأسئلة أولاً.');
                    return;
                }
                
                // Show loading state
                document.getElementById('submitQuizBtn').disabled = true;
                document.getElementById('submitQuizBtn').textContent = 'جاري إنشاء الدليل...';
                
                await generateStudyGuide(answeredQuestionsData);

                // Reset state
                document.getElementById('submitQuizBtn').disabled = false;
                document.getElementById('submitQuizBtn').textContent = 'إنهاء الاختبار وإنشاء دليل دراسي ✨';
            });
        }

        function handleAnswerClick(e) {
            const button = e.target;
            const isCorrect = button.dataset.isCorrect === 'true';
            const questionIndex = parseInt(button.dataset.questionIndex, 10);
            const parentQuestion = button.closest('div.bg-white');
            const rationaleElement = parentQuestion.querySelector(`#rationale-${questionIndex}`);
            const buttons = parentQuestion.querySelectorAll('.option-button');

            // Disable all buttons for this question
            buttons.forEach(btn => {
                btn.disabled = true;
                btn.classList.add('disabled');
            });
            
            // Add styling based on answer
            if (isCorrect) {
                button.classList.add('correct');
                showMessage('إجابة صحيحة! أحسنت.');
            } else {
                button.classList.add('incorrect');
                // Highlight the correct answer
                const correctAnswerButton = parentQuestion.querySelector('[data-is-correct="true"]');
                if (correctAnswerButton) {
                    correctAnswerButton.classList.add('correct');
                }
                showMessage('إجابة خاطئة. يمكنك مراجعة التفسير أدناه.');
            }

            // Show rationale
            rationaleElement.classList.remove('hidden');

            // Save the result for the study guide
            answeredQuestionsData[questionIndex] = {
                question: document.querySelector(`p:nth-child(${questionIndex + 1})`).textContent.replace(`السؤال ${questionIndex + 1}: `, ''),
                userAnswer: button.dataset.text,
                isCorrect: isCorrect,
                correctAnswer: buttons.find(btn => btn.dataset.isCorrect === 'true').dataset.text,
                rationale: rationaleElement.textContent.replace('التفسير:', '').trim()
            };
        }

        // --- Gemini Study Guide Generation ---
        async function generateStudyGuide(results) {
            studyGuideContainer.classList.remove('hidden');
            studyGuideContent.innerHTML = `<p class="text-center text-lg text-gray-500">جاري إعداد الدليل الدراسي...</p>`;

            const prompt = `بصفتك شيخًا أزهريًا، قم بإنشاء دليل دراسي باللغة العربية بناءً على نتائج اختبار القرآن التالية. ركز على النقاط التي أخطأ فيها الطالب واشرحها بتفصيل.
            النتائج: ${JSON.stringify(results)}`;

            const payload = {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": prompt
                            }
                        ]
                    }
                ],
                "tools": [{ "google_search": {} }],
                "systemInstruction": {
                    "parts": [
                        {
                            "text": "أنت شيخ أزهري مختص في علوم الدين. أجب بأسلوب سلس وميسر، وقم بإنشاء دليل دراسي بتنسيق Markdown. لا تضمن أي أكواد برمجية في الإجابة."
                        }
                    ]
                }
            };
            
            const studyGuideMarkdown = await callGeminiAPI(payload);
            
            if (studyGuideMarkdown) {
                // To render markdown, we just set innerHTML with the text.
                studyGuideContent.innerHTML = `
                    <p class="font-bold text-lg mb-4">هذا الدليل أُعد خصيصاً لك، بناءً على إجاباتك.</p>
                    <p class="text-sm text-gray-500 mb-6">**ملاحظة:** هذا الدليل مُلخص، ويمكنك دائمًا البحث عن المزيد من التفاصيل.</p>
                    ${studyGuideMarkdown.replace(/\n/g, '<br>')}
                `;
            } else {
                studyGuideContent.innerHTML = `<p class="text-center text-red-500">فشل في إنشاء الدليل الدراسي. الرجاء المحاولة مرة أخرى.</p>`;
            }
        }
    });
</script>

</body>
</html>
