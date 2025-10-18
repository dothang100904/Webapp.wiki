# User story 5:Route
## Định nghĩa
Routing là cách xác định cách ứng dụng phản hồi với các yêu cầu từ người dùng.
Chức năng: Cho phép bạn định nghĩa các đường dẫn (routes) mà ứng dụng sẽ xử lý.
Phương thức HTTP: Bạn có thể sử dụng các phương thức như GET để chỉ định hành động cho từng yêu cầu.
## Code
...
Route::get('/Thuvien','App\Http\Controllers\ThuvienController@displayThuvien');
...
<img width="1928" height="1040" alt="image" src="https://github.com/user-attachments/assets/db611b4f-a1a5-4ae3-9eef-aa66e71c8cc8" />
# Review
https://github.com/ngthanhs1/WebHocTap/raw/main/img/image.png
# User story 6:Controller
## Định nghĩa
Controller là một lớp PHP giúp xử lý các yêu cầu HTTP từ người dùng.Nó nhận yêu cầu, thực hiện các tác vụ như truy xuất dữ liệu từ cơ sở dữ liệu, và trả về phản hồi cho người dùng.
## Chức năng:
Xử lý yêu cầu HTTP: Nhận và xử lý các yêu cầu từ người dùng, như GET và POST.
Tách biệt logic: Giúp tách biệt logic xử lý yêu cầu khỏi định tuyến, làm cho mã nguồn dễ quản lý hơn.
Thực hiện các tác vụ như truy xuất dữ liệu từ cơ sở dữ liệu hoặc xác thực đầu vào của người dùng.
Tạo và trả về phản hồi cho người dùng, thường là HTML hoặc dữ liệu JSON.
## Code
...
public function index(Request $request)
    {
        // Lấy thông tin user hiện tại
        $user = Auth::user();
        $sort = $request->get('sort', 'created_desc');
        
        // Lấy các chủ đề của user hiện tại với thông tin câu hỏi
        // Sử dụng usergmail thay vì id vì đó là primary key
        $topicsQuery = Topic::where('user_id', $user->usergmail)
            ->withCount('questions');

        // Sắp xếp theo lựa chọn
        switch ($sort) {
            case 'name_asc':
                $topicsQuery->orderBy('name', 'asc');
                break;
            case 'updated_desc':
                $topicsQuery->orderBy('updated_at', 'desc');
                break;
            case 'created_asc':
                $topicsQuery->orderBy('created_at', 'asc');
                break;
            case 'created_desc':
            default:
                $topicsQuery->orderBy('created_at', 'desc');
                break;
        }

        $topics = $topicsQuery->get();
        
        return view('trangchinh', compact('user', 'topics'));
    }
...
# User story 7: View
## Lý thuyết
### Định nghĩa
Views là các template Blade được sử dụng để tạo ra HTML hiển thị cho người dùng.
Để sử dụng một view trong ứng dụng Laravel, bạn cần trả về nó từ phương thức controller.
Chức năng
### Chức năng
Tạo HTML động: Sử dụng Blade template để hiển thị dữ liệu từ cơ sở dữ liệu.
Phân tách logic và giao diện: Giúp tách biệt xử lý trong Controller với phần hiển thị cho người dùng.
Truyền dữ liệu dễ dàng: Cho phép gửi biến từ Controller sang View để hiển thị nội dung cụ thể.
Blade Templating Engine: Cung cấp cú pháp ngắn gọn, hỗ trợ điều kiện và vòng lặp.
Tái sử dụng: Có thể tạo template chung để dùng lại cho nhiều View, tiết kiệm thời gian và công sức.
## Code
...
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thu vien</title>
</head>
<body>
    <div>
        {{$trangName[0]}}

         {{$trangName[1]}}

          {{$trangName[2]}}
    </div>
</body>
</html>
...
## Review trang
<img width="1928" height="1040" alt="image" src="https://github.com/user-attachments/assets/d53ee06f-ab29-48b3-8ba2-9dd9258d8921" />
