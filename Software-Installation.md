# Cài đặt Julia và Pluto

## Step 1: Install Julia 1.6.1

Tải Julia tại [https://julialang.org/downloads](https://julialang.org/downloads) cho hệ điều hành của máy (Linux x86, Mac, Windows, etc).

## Step 2: Run Julia

Sau khi cài đặt, **chắc chắn rằng bạn có thể khởi động Julia**. Sau khi khởi động Julia, hãy thử dòng lệnh `1 + 1`:

![image](https://user-images.githubusercontent.com/6933510/91439734-c573c780-e86d-11ea-8169-0c97a7013e8d.png)

*Trước khi đến bước tiếp theo, chắc chắn rằng bạn có thể dùng dòng lệnh `1+1`*

## Step 3: Install [`Pluto`](https://github.com/fonsp/Pluto.jl)

Sau đó chúng ta sẽ cài đặt [**Pluto notebook**](https://github.com/fonsp/Pluto.jl/blob/master/README.md) mà chúng ta sẽ sử dụng trong suốt khóa học. . Pluto là một _môi trường lập trình của Julia_ được thiết kế để tương tác và các thí nghiệm nhanh.

Khởi động **Julia REPL**. Nhập dòng lệnh sau:

`julia>` prompt:
```julia
julia> ]

(@v1.6) pkg>
```

Dòng chuyển sang màu xanh lam và chuyển thành `pkg>`, cho bạn biết rằng bạn hiện đang ở _chế độ package manager_. Chế độ này cho phép bạn thực hiện các thao tác trên ** package **.

Cài đặt `Pluto` bằng dòng lệnh sau và nhấn `Enter`:

```julia
(@v1.6) pkg> add Pluto
```

Quá trình cài đặt có thể tốn thời gian nhất định.

![image](https://user-images.githubusercontent.com/6933510/91440380-ceb16400-e86e-11ea-9352-d164911774cf.png)

Sau đó bạn có thể đóng Julia.

## Step 4: Sử dụng trình duyệt: Mozilla Firefox or Google Chrome
Chúng tôi cần một trình duyệt hiện đại để sử dụng Pluto như Firefox và Chrome.


# Sử dụng Pluto
Lặp lại các bước sau bất cứ khi nào bạn muốn làm một computer lab hoặc bài tập về nhà.

## Step 1: Start Pluto

Khởi động **Julia REPL**. Nhập dòng lệnh sau:

```julia
julia> using Pluto

julia> Pluto.run()
```

![image](https://user-images.githubusercontent.com/6933510/91441094-eb01d080-e86f-11ea-856f-e667fdd9b85c.png)

Trình duyệt sẽ tự động mở giao diện Pluto notebook.

![image](https://user-images.githubusercontent.com/6933510/91441391-6a8f9f80-e870-11ea-94d0-4ef91b4e2242.png)

> Chúng ta có thể xem qua các **sample notebooks** để biết cơ chế hoạt động của Pluto notebook. Samples 1, 2 và 6 có thể sử dụng để để học Julia. 
> 

## Step 2a: Opening a notebook from the web

Đây là menu chính - các bạn có thể tạo notebook hoặc mở notebook sẵn có. Các computer labs và homework sẽ có các _template notebook_ ở trên GitHub repository này. Để mở một notebook _paste URL vào ô màu xanh_ và nhấn ENTER.

Lecture 1 có [url](https://github.com/tuando257/math-bio-modelling/blob/main/lecture1/notebook/lecture1notebook.jl). Copy link này vào ô rồi ấn `Enter`

![image](https://user-images.githubusercontent.com/6933510/91441968-6b750100-e871-11ea-974e-3a6dfd80234a.png) 

## Step 2b: Opening an existing notebook file
Khi bạn sử dụng Pluto các lần sau, những notebooks gần nhất sẽ ở trên main menu, có thể click vào để khởi động.

Nếu bạn muốn chạy một local notebook mà bạn chưa mở trước đó, thì bạn cần nhập _full path_ vào ô màu xanh như bước 2a. Các tìm full path ở bước 3.

## Step 3: Saving a notebook
Đầu tiên chúng ta cần tạo folder để lưu notebook 

Sau đó ta cần biết _absolute path_ của folder. Ví dụ:

- `C:\\Users\\fonsi\\Documents\\18S191_assignments\\` on Windows

- `/Users/fonsi/Documents/18S191_assignments/` on MacOS

- `/home/fonsi/Documents/18S191_assignments/` on Ubuntu

Khi đã biết absolute path, trở lại Pluto notebook và nhấn _"Save notebook..."_. 

![image](https://user-images.githubusercontent.com/6933510/91444741-77fb5880-e875-11ea-8f6b-02c1c319e7f3.png)

Nhập path **path+filename vào notebook**:

![image](https://user-images.githubusercontent.com/6933510/91444565-366aad80-e875-11ea-8ed6-1265ded78f11.png)

Click _Choose_.


