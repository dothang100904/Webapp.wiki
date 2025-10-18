# User story 8
## Database
Cơ sở dữ liệu (Database) là tập hợp có tổ chức của các dữ liệu được lưu trữ trên máy tính nhằm phục vụ cho việc lưu trữ, quản lý và truy xuất thông tin một cách có hệ thống và hiệu quả.
Cơ sở dữ liệu là nền tảng quan trọng của mọi hệ thống phần mềm, từ ứng dụng web, di động cho đến hệ thống doanh nghiệp.
...
composer require aiven/aiven-laravel
...
<img width="717" height="223" alt="image" src="https://github.com/user-attachments/assets/a54bd34b-03b0-4c49-90a0-1ec96c1c91ad" />
# Model
## 1. Khái niệm
Model là một class, kiểu của một đối tượng. Đối tượng được miêu tả thông qua các biến và các phương thước
## 2. Code: Create model_Hoctap
...
class Question extends Model
{
    use HasFactory;

    protected $fillable = ['topic_id', 'content'];

    // Quan hệ
    public function topic()   { return $this->belongsTo(Topic::class); }
    public function choices() { return $this->hasMany(Choice::class); }

    // Helper: ID đáp án đúng (nếu bạn thiết kế 1 đáp án đúng)
    public function correctChoiceId(): ?int
    {
        $choice = $this->choices()->where('is_correct', true)->first();
        return $choice?->id;
    }
}
}
...
...
class Question extends Model
{
    use HasFactory;

    protected $fillable = ['topic_id', 'content'];

    // Quan hệ
    public function topic()   { return $this->belongsTo(Topic::class); }
    public function choices() { return $this->hasMany(Choice::class); }

    // Helper: ID đáp án đúng (nếu bạn thiết kế 1 đáp án đúng)
    public function correctChoiceId(): ?int
    {
        $choice = $this->choices()->where('is_correct', true)->first();
        return $choice?->id;
    }
}
...
...
class Choice extends Model
{
    use HasFactory;

    protected $fillable = ['question_id', 'content', 'is_correct'];

    protected $casts = [
        'is_correct' => 'boolean',
    ];

    // Quan hệ
    public function question() { return $this->belongsTo(Question::class); }
}
...
...
class ThongKe extends Model
{
    use HasFactory;

    protected $table = 'thongke';

    protected $fillable = [
        'user_id','topic_id','score','total_questions',
        'started_at','finished_at'
    ];

    protected $casts = [
        'started_at'  => 'datetime',
        'finished_at' => 'datetime',
    ];

    public function user(){ return $this->belongsTo(User::class); }
    public function topic(){ return $this->belongsTo(Topic::class); }

    // % đúng = score / total_questions * 100
    public function getAccuracyAttribute(): float
    {
        return $this->total_questions > 0
            ? round($this->score * 100 / $this->total_questions, 2)
            : 0.0;
    }
}
...
...
class ThongKe extends Model
{
    use HasFactory;

    protected $table = 'thongke';

    protected $fillable = [
        'user_id','topic_id','score','total_questions',
        'started_at','finished_at'
    ];

    protected $casts = [
        'started_at'  => 'datetime',
        'finished_at' => 'datetime',
    ];

    public function user(){ return $this->belongsTo(User::class); }
    public function topic(){ return $this->belongsTo(Topic::class); }

    // % đúng = score / total_questions * 100
    public function getAccuracyAttribute(): float
    {
        return $this->total_questions > 0
            ? round($this->score * 100 / $this->total_questions, 2)
            : 0.0;
    }
}
...
# User story 9
## Migration
### 1. Khái niệm
Migration trong Laravel là công cụ quản lý cấu trúc cơ sở dữ liệu (database schema) thông qua mã nguồn.
Thay vì tạo bảng và cột thủ công trong phpMyAdmin hoặc SQL, lập trình viên có thể định nghĩa cấu trúc bảng bằng mã PHP.
Mỗi khi thay đổi cấu trúc (thêm bảng, thêm cột, đổi kiểu dữ liệu, xóa cột, v.v.), ta chỉ cần chạy lệnh Artisan để cập nhật cơ sở dữ liệu tự động.
### 2. Code: Thuc hien bang code
...
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('topics', function (Blueprint $table) {
            $table->id();
            $table->string('usergmail', 50); // Sử dụng string để tham chiếu đến usergmail
            $table->string('name');         // tên chủ đề
            $table->string('slug');         // slug duy nhất theo user
            $table->timestamps();

            // Tạo foreign key constraint
            $table->foreign('user_id')->references('usergmail')->on('Users')->cascadeOnDelete();
            $table->unique(['user_id','slug']);
            $table->unique(['user_id','nam### e']); // (tuỳ chọn) tránh trùng tên trong 1 user
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('topics');
    }
};
...
### 3.Demo
...
@ngthanhs1 ➜ /workspaces/WebHocTap/Hoctap (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Running migrations.  

  2025_09_17_142425_create_questions_table ............................................................................................ 10.22ms DONE
  2025_09_17_142425_create_topics_table ................................................................................................ 3.53ms DONE
  2025_09_17_142426_create_choices_table ............................................................................................... 4.18ms DONE
  2025_09_17_142554_create_thongke__table .............................................................................................. 4.01ms DONE
...
# User story 10
## Eloquent ORM
### 1. Khái niệm
Eloquent ORM (Object-Relational Mapping) là thư viện ORM mặc định của Laravel, giúp lập trình viên thao tác với cơ sở dữ liệu thông qua mô hình hướng đối tượng.
Thay vì phải viết truy vấn SQL thủ công (SELECT, INSERT, UPDATE, DELETE), Eloquent cho phép làm việc trực tiếp với Model — mỗi model đại diện cho một bảng trong cơ sở dữ liệu.
### 2. Code
...
class User extends Model
{
    use HasFactory;

    protected $fillable = [
        'name', 'email', 'password', 'role'
    ];

    // Một người dùng có thể tạo nhiều khóa học
    public function courses()
    {
        return $this->hasMany(Course::class);
    }

    // Một người dùng có thể làm nhiều bài quiz
    public function quizzes()
    {
        return $this->hasMany(Quiz::class);
    }
}
...
