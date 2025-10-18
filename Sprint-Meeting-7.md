# User Story 14: Phát triển Resfful API trong Laravel
## User Story 15: API Controller
## Miêu tả
RESTful API là kiến trúc giúp hệ thống giao tiếp với nhau thông qua giao thức HTTP, sử dụng các phương thức như GET, POST, PUT, PATCH, DELETE để thao tác dữ liệu (CRUD).
## Miêu tả
RESTful API là kiến trúc giúp hệ thống giao tiếp với nhau thông qua giao thức HTTP, sử dụng các phương thức như GET, POST, PUT, PATCH, DELETE để thao tác dữ liệu (CRUD).
Mỗi tài nguyên (resource) như user, product, order... được đại diện bởi một URL duy nhất (endpoint).
GET /api/products → lấy danh sách sản phẩm

POST /api/products → thêm sản phẩm mới

GET /api/products/1 → xem chi tiết sản phẩm có id=1

PUT /api/products/1 → cập nhật toàn bộ sản phẩm

DELETE /api/products/1 → xóa sản phẩm
<img width="1921" height="1033" alt="image" src="https://github.com/user-attachments/assets/c9668819-d8b3-4549-a029-99f554675d6d" />

Demo
Demo của API hiện thị
<img width="1921" height="1033" alt="image" src="https://github.com/user-attachments/assets/65c6b14b-5732-4942-9b80-082d6a1098f1" />

Code

Api của Topics
...
public function index()
    {
        $topics = \App\Models\Topic::all();
        return response()->json($topics);
    }
## Api của Questions

...
public function index()
    {
        $questions = Question::with('choices')->get();
        return response()->json($questions);
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        $data = $request->validate([
            'topic_id' => ['required','integer','exists:topics,id'],
            'content'  => ['required','string','max:1000'],
            'choices'  => ['nullable','array'],
            'choices.*.content' => ['required_with:choices','string','max:1000'],
            'choices.*.is_correct' => ['nullable','boolean'],
        ]);

        $question = Question::create([
            'topic_id' => $data['topic_id'],
            'content'  => $data['content'],
        ]);

        if (!empty($data['choices'])) {
            foreach ($data['choices'] as $choiceData) {
                $question->choices()->create([
                    'content' => $choiceData['content'],
                    'is_correct' => (bool)($choiceData['is_correct'] ?? false),
                ]);
            }
        }

        return response()->json($question->load('choices'), 201);
    }

    /**
     * Display the specified resource.
     */
    public function show(string $id)
    {
        $question = Question::with('choices')->find($id);
        if (!$question) {
            return response()->json(['error' => 'Question not found'], 404);
        }
        return response()->json($question);
    }
...
## Api của Choices
...
public function index()
    {
        $choices = Choice::all();
        return response()->json($choices);
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        $data = $request->validate([
            'question_id' => ['required','integer','exists:questions,id'],
            'content' => ['required','string','max:1000'],
            'is_correct' => ['nullable','boolean'],
        ]);

        $choice = Choice::create([
            'question_id' => $data['question_id'],
            'content' => $data['content'],
            'is_correct' => (bool)($data['is_correct'] ?? false),
        ]);

        return response()->json($choice, 201);
    }

    /**
     * Display the specified resource.
     */
    public function show(string $id)
    {
        $choice = Choice::find($id);
        if (!$choice) {
            return response()->json(['error' => 'Choice not found'], 404);
        }
        return response()->json($choice);
    }
...
## PA Cotroller
<img width="1928" height="1040" alt="image" src="https://github.com/user-attachments/assets/5f49f1be-e05a-476c-be0a-5b739aae5bc6" />
<img width="1921" height="1033" alt="image" src="https://github.com/user-attachments/assets/08dc8401-d555-49c6-96fb-4122c516d8e8" />
