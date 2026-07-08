# Script Parser - Tách Kịch Bản

App tách kịch bản từ văn bản bình thường sang dạng mốc thời gian và tách câu.

## Tính năng

✨ **Tách câu thông minh**:
- Tách theo dấu chấm (`.`)
- Tách theo dấu phẩy (`,`)
- Xoá khoảng trắng thừa

⏱️ **Tính toán mốc thời gian**:
- Tự động tính thời gian dựa trên số từ
- Định dạng `[H:MM:SS]` hoặc `[M:SS]`

💾 **Nhập/Xuất linh hoạt**:
- Nhập từ file
- Nhập trực tiếp từ console
- Xuất kết quả ra file

## Cài đặt

```bash
npm install
```

## Sử dụng

### Chạy app

```bash
npm start
```

### Ví dụ

Input:
```
You swipe right. You swipe left. In half a second, your brain has already made a judgment about a stranger's entire genetic future. It feels casual. It feels modern. But the real answer to how you choose a partner is far stranger, and it was written tens of thousands of years before phones existed.
```

Output:
```
[0:00] You swipe right,
[0:01] you swipe left.
[0:02] In half a second,
[0:04] your brain has already made a judgment about a stranger's entire genetic future.
[0:10] It feels casual,
[0:11] it feels modern.
[0:12] But the real answer to how you choose a partner is far stranger,
[0:16] and it was written tens of thousands of years before phones existed.
```

## Cấu hình

Bạn có thể thay đổi tốc độ đọc (từ/giây) bằng cách sửa trong file `src/index.js`:

```javascript
const parser = new ScriptParser(2.5); // 2.5 từ/giây (mặc định)
```

Tăng số để text chạy nhanh hơn, giảm số để text chạy chậm hơn.

## API

### `ScriptParser(wordsPerSecond)`

Tạo một instance parser.

- `wordsPerSecond` (default: 2.5) - Tốc độ đọc trung bình

### `parse(script)`

Tách kịch bản thành các câu có mốc thời gian.

**Tham số:**
- `script` (string) - Văn bản gốc

**Return:** Array các object có cấu trúc:
```javascript
{
  timestamp: "[0:00]",
  sentence: "You swipe right,",
  duration: 1.2
}
```

### `formatOutput(parsedScript)`

Định dạng output để in ra.

**Tham số:**
- `parsedScript` (Array) - Kết quả từ `parse()`

**Return:** String định dạng

## Ví dụ sử dụng trong code

```javascript
import { ScriptParser } from "./src/scriptParser.js";

const parser = new ScriptParser(2.5);
const script = "Your text here...";
const result = parser.parse(script);

console.log(parser.formatOutput(result));
```

## License

MIT
