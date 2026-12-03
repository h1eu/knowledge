---
id: flutter.networking.websockets_graphql
title: WebSockets and GraphQL
summary: WebSocket là một kết nối TCP sống lâu, hai chiều, được nâng cấp từ một request HTTP, trên đó client và server gửi message cho nhau bất cứ lúc nào; GraphQL là ngôn ngữ truy vấn có kiểu trên một schema, cho client tự mô tả đúng hình dạng dữ liệu cần lấy trong một request. WebSocket đổi thời điểm dữ liệu tới (server chủ động đẩy), GraphQL đổi hình dạng dữ liệu tới (client chọn field). Bài đi từ giao thức RFC 6455 và web_socket_channel tới kết nối bền vững (heartbeat, reconnect có backoff và jitter, đồng bộ lại), rồi tới GraphQL với graphql và graphql_codegen (normalized cache, policy, partial data, phân trang cursor, subscription qua graphql-transport-ws).
status: published
difficulty: advanced
depth: deep-dive
estimated_reading_time: 42 phút
tags: [flutter, session-05, networking, websocket, web-socket-channel, realtime, reconnect, graphql, graphql-codegen, normalized-cache, subscription]
prerequisites: [flutter.async.streams, flutter.async.futures_async_await, flutter.networking.http_rest_dio, flutter.networking.json_serialization_codegen]
related: [flutter.session05.overview, flutter.networking.authentication_tokens, flutter.state.changenotifier_valuenotifier, flutter.state.rxdart_reactive_streams, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Giải thích được cách một kết nối WebSocket được thiết lập và duy trì theo RFC 6455 (handshake Upgrade, frame, ping/pong, close code), và cách web_socket_channel ánh xạ nó thành ready, stream và sink.
  - Triển khai được một kết nối WebSocket bền vững trong app - heartbeat, reconnect với exponential backoff và jitter, đồng bộ lại dữ liệu bị lỡ sau reconnect, đóng và mở lại theo vòng đời app.
  - Giải thích được schema, query, mutation, subscription của GraphQL và cách normalized cache chuẩn hoá response theo __typename cộng id để một mutation cập nhật mọi màn hình đang hiển thị cùng object.
  - Áp dụng được graphql cùng graphql_codegen để gọi operation có kiểu, chọn fetch policy và error policy, xử lý partial data kèm errors, phân trang theo cursor và nhận subscription qua graphql-transport-ws.
  - Phân biệt được khi nào dùng WebSocket, SSE, polling, REST hay GraphQL, và đối chiếu được với OkHttp WebSocket và Apollo Kotlin.
knowledge_gap: >
  Thiếu kiến thức này, lập trình viên mở WebSocket như mở một request HTTP: không biết kết nối có thể chết im lặng hàng phút,
  reconnect ngay lập tức theo vòng lặp làm sập server khi nó vừa khởi động lại, mất tin nhắn trong khoảng mất mạng mà không
  ai nhận ra, và để app giữ socket mở trong background tới khi hệ điều hành cắt. Với GraphQL, họ coi HTTP 200 là thành công
  trong khi errors có lỗi, quên id hoặc __typename nên cache không chuẩn hoá và màn hình không cập nhật sau mutation, viết lại
  model bằng tay lệch schema, và dùng nhầm subprotocol cũ khiến subscription không bao giờ nhận được dữ liệu.
---

# WebSockets and GraphQL

## Vấn đề cần giải quyết

Ở [5.1.1 REST APIs with http and Dio](http_rest_dio.md), mọi tương tác với server đi theo một khuôn: **client hỏi, server trả lời một lần, kết nối xong việc**. Khuôn đó đủ cho đa số màn hình, nhưng vỡ ở hai chỗ.

**Chỗ thứ nhất là thời điểm.** Màn chat, bảng thông báo, vị trí tài xế, trạng thái build CI: dữ liệu đổi ở phía server, vào lúc client không biết trước. Với REST, cách duy nhất là hỏi lại liên tục:

```dart
// Polling: hỏi server mỗi 3 giây xem có tin nhắn mới không.
final timer = Timer.periodic(const Duration(seconds: 3), (_) async {
  final response = await client.get(Uri.parse('$baseUrl/rooms/42/messages?after=$lastSeq'));
  // Đa số lần gọi trả về danh sách rỗng: tốn pin, tốn băng thông, tốn tài nguyên server.
  // Tin nhắn mới vẫn tới trễ trung bình 1,5 giây.
});
```

Polling dày thì tốn pin và đè server; polling thưa thì chậm. Không có điểm cân bằng tốt, vì **client không biết khi nào nên hỏi**. Cần một kênh để server tự đẩy dữ liệu xuống lúc nó có.

**Chỗ thứ hai là hình dạng.** Endpoint REST trả một hình dạng cố định do server quyết định. Màn danh sách chỉ cần tên và số sao của repository nhưng nhận về cả trăm field (**over-fetching**, lấy thừa); màn chi tiết cần repository, chủ sở hữu và năm issue mới nhất nên phải gọi ba endpoint nối tiếp (**under-fetching**, lấy thiếu, kéo theo nhiều round trip). Mỗi lần UI đổi, backend phải thêm endpoint hoặc tham số `?fields=`. Cần một cách để **client tự mô tả** dữ liệu nó cần, và nhận đúng hình dạng đó trong một request.

Bài này giải hai vấn đề đó bằng hai công cụ khác nhau, đôi khi dùng chung: WebSocket cho vấn đề thời điểm, GraphQL cho vấn đề hình dạng, và GraphQL subscription chạy trên WebSocket khi cần cả hai.

## Sau khi học xong

- Giải thích được cách một kết nối WebSocket được thiết lập và duy trì theo RFC 6455 (handshake Upgrade, frame, ping/pong, close code), và cách web_socket_channel ánh xạ nó thành ready, stream và sink.
- Triển khai được một kết nối WebSocket bền vững trong app - heartbeat, reconnect với exponential backoff và jitter, đồng bộ lại dữ liệu bị lỡ sau reconnect, đóng và mở lại theo vòng đời app.
- Giải thích được schema, query, mutation, subscription của GraphQL và cách normalized cache chuẩn hoá response theo __typename cộng id để một mutation cập nhật mọi màn hình đang hiển thị cùng object.
- Áp dụng được graphql cùng graphql_codegen để gọi operation có kiểu, chọn fetch policy và error policy, xử lý partial data kèm errors, phân trang theo cursor và nhận subscription qua graphql-transport-ws.
- Phân biệt được khi nào dùng WebSocket, SSE, polling, REST hay GraphQL, và đối chiếu được với OkHttp WebSocket và Apollo Kotlin.

## WebSockets and GraphQL là gì?

**WebSocket** là một kết nối TCP sống lâu và hai chiều, được mở bằng cách *nâng cấp* (Upgrade) một request HTTP; sau handshake, client và server gửi message cho nhau bất cứ lúc nào trên cùng kết nối đó, cho tới khi một bên đóng. **GraphQL** là một ngôn ngữ truy vấn có kiểu, chạy trên một **schema** do server công bố; client gửi một document mô tả chính xác các field cần lấy, server trả về JSON đúng hình dạng document đó.

**Mental model: hai trục của một API.** Mọi API trả lời hai câu: dữ liệu tới *khi nào*, và dữ liệu tới *có hình dạng gì*. REST cố định cả hai: tới khi client hỏi, hình dạng do server định. **WebSocket đổi trục thời điểm**: server đẩy lúc có dữ liệu. **GraphQL đổi trục hình dạng**: client chọn field. GraphQL subscription chạy trên WebSocket là điểm đổi cả hai trục cùng lúc.

Hai trục độc lập nên chọn công nghệ cũng độc lập: một app có thể dùng REST cho hầu hết màn hình, WebSocket thô cho chat, và GraphQL cho màn khám phá dữ liệu phức tạp. Phần cuối bài có bảng chọn theo nhu cầu.

## Cách hoạt động

Phần 1–6 là WebSocket: giao thức, package, rồi các kỹ thuật biến một kết nối dễ vỡ thành một kênh dùng được trong production. Phần 7–13 là GraphQL: ngôn ngữ, client, codegen, cache, lỗi, phân trang và subscription.

### 1. Giao thức WebSocket: handshake, frame, ping/pong, close

[RFC 6455](https://www.rfc-editor.org/rfc/rfc6455) (12/2011) định nghĩa WebSocket gồm hai phần: một **handshake** dùng HTTP/1.1 và một **giao thức frame** chạy trên kết nối TCP còn lại sau đó.

**Handshake.** Client gửi một request `GET` bình thường kèm các header xin nâng cấp: `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Version: 13`, và `Sec-WebSocket-Key` là 16 byte ngẫu nhiên mã hoá base64. Server đồng ý thì trả **`101 Switching Protocols`** kèm `Sec-WebSocket-Accept`, là base64 của SHA-1 (`key` nối với GUID cố định `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`). Giá trị này không phải cơ chế bảo mật; nó chứng minh server thật sự hiểu WebSocket chứ không phải một proxy HTTP vô tình trả 101. Từ đây, kết nối TCP không còn nói HTTP nữa.

Có thể quan sát handshake thật với server echo mà cookbook Flutter dùng, `echo.websocket.org`, bằng chính key ví dụ trong RFC:

```bash
curl -s --http1.1 -i -N \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://echo.websocket.org/
```

```text
HTTP/1.1 101 Switching Protocols
upgrade: websocket
connection: Upgrade
sec-websocket-accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

`s3pPLMBiTxaQ9kYGzzhZRbK+xOo=` đúng là giá trị RFC 6455 tính cho key đó ở mục 1.3. Lưu ý `--http1.1`: handshake của RFC 6455 chỉ định nghĩa trên HTTP/1.1; chạy WebSocket trên HTTP/2 và HTTP/3 là hai RFC riêng (8441, 9220) mà client di động hiện nay ít dùng.

Handshake là HTTP nên mang theo được mọi thứ của HTTP: cookie, header `Authorization`, và **subprotocol** qua `Sec-WebSocket-Protocol`. Subprotocol là tên một giao thức tầng ứng dụng chạy bên trong WebSocket (ví dụ `graphql-transport-ws` ở phần 13); client đề xuất danh sách, server chọn một.

**Frame.** Sau handshake, dữ liệu đi theo từng **frame**. Mỗi frame có `opcode` cho biết loại:

| Opcode | Loại | Ý nghĩa |
|---|---|---|
| `0x1` | text | Payload là UTF-8 (thường là JSON) |
| `0x2` | binary | Payload là byte tuỳ ý (protobuf, ảnh) |
| `0x0` | continuation | Phần tiếp theo của một message bị chia thành nhiều frame |
| `0x8` | close | Bắt đầu đóng kết nối, kèm close code và lý do |
| `0x9` | ping | Hỏi "còn sống không?" |
| `0xA` | pong | Trả lời ping (hoặc heartbeat một chiều) |

Ba opcode cuối là **control frame**: payload tối đa 125 byte, có thể chen giữa các frame của một message dài. Một message ở tầng ứng dụng (một chuỗi JSON) có thể đi trong một hoặc nhiều frame; thư viện ghép lại trước khi giao cho code của bạn, nên ở Dart bạn chỉ thấy `String` hoặc `List<int>`.

**Ping/pong.** Bên nhận ping phải trả pong càng sớm càng tốt. Đây là cách duy nhất ở tầng giao thức để biết đầu kia còn sống: TCP có thể ở trạng thái **half-open** (một bên đã mất, ví dụ điện thoại chuyển từ Wi-Fi sang 4G, nhưng bên kia không nhận được gói FIN nào) hàng phút mà không báo lỗi. Phần 4 dựa vào cơ chế này.

**Close.** Một bên gửi frame close kèm **close code** 2 byte và lý do dạng text; bên kia gửi lại frame close; rồi TCP đóng. Các code hay gặp:

| Code | Hằng số trong `package:web_socket_channel/status.dart` | Ý nghĩa và cách phản ứng |
|---|---|---|
| 1000 | `normalClosure` | Đóng bình thường, không reconnect |
| 1001 | `goingAway` | Một bên rời đi (server tắt để deploy, trình duyệt rời trang); reconnect sau |
| 1002, 1003, 1007 | `protocolError`, `unsupportedData`, `invalidFramePayloadData` | Lỗi giao thức hoặc dữ liệu; reconnect thường không giúp |
| 1006 | `abnormalClosure` | Không bao giờ được gửi trên dây: thư viện tự gán khi kết nối mất mà không có frame close |
| 1008 | `policyViolation` | Server từ chối theo chính sách (thường là auth); đừng reconnect mù quáng |
| 1011 | `internalServerError` | Server gặp lỗi; reconnect có backoff |
| 4000–4999 | (không có) | Dải riêng cho ứng dụng, ví dụ `4401`, `4403` của `graphql-transport-ws` |

Close code là thông tin quan trọng nhất để quyết định có reconnect hay không (phần 5).

> [!WARNING]
> Bảng trên là các code *nhận được*. Phía client, `web_socket_channel` 3.x đi qua `package:web_socket`, và `close` ở đó chỉ nhận **`1000` hoặc `3000–4999`** (giống API `WebSocket` của trình duyệt). `sink.close(status.goingAway)` như README cũ của package ném `ArgumentError` bất đồng bộ, không gửi frame close và để kết nối treo. Client đóng chủ động bằng `normalClosure` (1000), hoặc một code riêng trong dải 4000–4999 nếu server cần phân biệt lý do.

**Luồng chạy của một phiên WebSocket:**

1. Client gửi `GET` với `Upgrade: websocket` và `Sec-WebSocket-Key`.
2. Server trả `101 Switching Protocols` với `Sec-WebSocket-Accept`; kết nối TCP giờ là kênh WebSocket.
3. Hai bên gửi text/binary frame theo cả hai chiều, không cần hỏi trước.
4. Định kỳ một bên gửi ping, bên kia trả pong.
5. Một bên gửi close kèm code, bên kia gửi lại close, TCP đóng.

```mermaid
sequenceDiagram
    participant C as Client (app)
    participant S as Server
    C->>S: (1) GET /chat, Upgrade websocket, Sec-WebSocket-Key
    S-->>C: (2) 101 Switching Protocols, Sec-WebSocket-Accept
    C->>S: (3) text frame {"type":"send"}
    S-->>C: (3) text frame {"type":"message"}
    S-->>C: (3) text frame khi có tin mới, không cần client hỏi
    C->>S: (4) ping
    S-->>C: (4) pong
    S->>C: (5) close 1001 going away
    C-->>S: (5) close, gửi lại code 1001
```

### 2. web_socket_channel: WebSocketChannel, ready, stream, sink

[`web_socket_channel`](https://pub.dev/packages/web_socket_channel) (3.0.3, publisher `tools.dart.dev`, nằm trong monorepo `dart-lang/http`) là package chính thức để dùng WebSocket trong Dart và Flutter. Nó biểu diễn một kết nối là một **`StreamChannel`**: một cặp `stream` (message nhận được) và `sink` (nơi bạn đưa message cần gửi). Đây đúng là `Stream` và `StreamSink` của [1.3.2 Streams](../../session_01/async/streams.md), nên mọi thứ đã học về listen, cancel, `await for`, `StreamBuilder` áp dụng nguyên vẹn.

Các thành phần của `WebSocketChannel`:

- **`WebSocketChannel.connect(uri, protocols: ...)`**: trả về channel **ngay lập tức, đồng bộ**, trong khi handshake còn đang chạy.
- **`ready`**: `Future<void>` hoàn thành khi handshake xong; hoàn thành với lỗi nếu không kết nối được: `WebSocketChannelException` (bọc lỗi gốc như `SocketException`), hoặc `TimeoutException` khi đặt `connectTimeout`. Tài liệu yêu cầu `await channel.ready` trước khi gửi dữ liệu.
- **`stream`**: nhận `String` (text frame) hoặc `List<int>` (binary frame). Đây là stream **single-subscription**: chỉ listen được một lần. Khi server đóng, stream phát `done`; khi kết nối thất bại, stream phát một lỗi rồi `done`.
- **`sink.add(...)`**: gửi `String` thành text frame, `List<int>` thành binary frame. **`sink.close([code, reason])`** gửi frame close (code chỉ được là `1000` hoặc `3000–4999`, xem cảnh báo ở phần 1).
- **`closeCode`, `closeReason`**: `null` khi còn mở; có giá trị sau khi đóng, dùng để quyết định reconnect.
- **`protocol`**: subprotocol server đã chọn.

`WebSocketChannel` là một `abstract interface`. Từ 3.0.0, `connect` dùng cài đặt trên package [`web_socket`](https://pub.dev/packages/web_socket): trên mobile/desktop là `dart:io WebSocket`, trên web là `WebSocket` của trình duyệt. Các cách tạo channel:

| Cách tạo | Chạy trên | Thêm được |
|---|---|---|
| `WebSocketChannel.connect` | Mọi nền tảng | Chỉ `protocols`; không gắn được header |
| `IOWebSocketChannel.connect` (`package:web_socket_channel/io.dart`) | Android, iOS, desktop | `headers` (ví dụ `Authorization`), `pingInterval`, `connectTimeout`, `customClient` |
| `HtmlWebSocketChannel` (`package:web_socket_channel/html.dart`) | Web | Kiểu binary (`BinaryType`); trình duyệt không cho gắn header tuỳ ý |
| `AdapterWebSocketChannel(socket)` | Theo `socket` | Bọc mọi cài đặt `package:web_socket`, ví dụ `CupertinoWebSocket` (NSURLSession) hay `OkHttpWebSocket` (thử nghiệm) |

API `WebSocket` của trình duyệt không có tham số header, nên auth trên web đi qua cookie, query parameter (dễ lộ trong log), hoặc message đầu tiên sau khi mở (cách `graphql-transport-ws` làm). Gắn và làm mới token là phạm vi của [5.1.3 Authentication and Token Handling](authentication_tokens.md).

#### Ví dụ: ô chat với server echo

**Bài toán:** cookbook chính thức "Communicate with WebSockets" dựng một màn hình gửi text lên `wss://echo.websocket.org` và hiện message server gửi lại. Bản gốc mở channel ngay trong `State` và không xử lý lỗi kết nối; bản dưới giữ nguyên cấu trúc, thêm chờ `ready`, hiện lỗi, và lưu lịch sử message để thấy rõ `stream` là chuỗi sự kiện chứ không phải một giá trị.

**Luồng chạy:**

1. `initState` gọi `WebSocketChannel.connect`; channel trả về ngay, handshake chạy nền.
2. Listen `stream` **một lần** ở `initState`; mỗi message thêm vào `_received` và `setState`.
3. `ready` lỗi (mất mạng, sai URL) thì lưu lỗi để hiện; đồng thời `stream` cũng phát lỗi rồi `done`.
4. Bấm gửi: chỉ `sink.add` khi `ready` đã xong.
5. Server echo trả lại đúng chuỗi đó: quay lại bước 2.
6. `dispose` đóng channel bằng `sink.close(normalClosure)`.

```mermaid
sequenceDiagram
    participant UI as EchoChatScreen
    participant Ch as WebSocketChannel
    participant S as echo.websocket.org
    UI->>Ch: (1) connect(uri)
    Ch->>S: (1) handshake
    UI->>Ch: (2) stream.listen
    S-->>Ch: 101
    Ch-->>UI: (3) ready hoàn thành
    UI->>Ch: (4) sink.add("Xin chào")
    Ch->>S: (4) text frame
    S-->>Ch: (5) text frame "Xin chào"
    Ch-->>UI: (5) stream phát "Xin chào" rồi setState
    UI->>Ch: (6) sink.close(1000)
```

Ví dụ dùng widget Material, xem [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md).

```dart
// lib/echo_chat_screen.dart
import 'dart:async';

import 'package:material_ui/material_ui.dart';
import 'package:web_socket_channel/status.dart' as ws_status;
import 'package:web_socket_channel/web_socket_channel.dart';

class EchoChatScreen extends StatefulWidget {
  const EchoChatScreen({super.key});

  @override
  State<EchoChatScreen> createState() => _EchoChatScreenState();
}

class _EchoChatScreenState extends State<EchoChatScreen> {
  final _controller = TextEditingController();
  final _received = <String>[];
  late final WebSocketChannel _channel;
  late final StreamSubscription<Object?> _subscription;
  bool _ready = false;
  Object? _error;

  @override
  void initState() {
    super.initState();
    _channel = WebSocketChannel.connect(Uri.parse('wss://echo.websocket.org')); // (1)
    _subscription = _channel.stream.listen(                                     // (2) listen đúng một lần
      (message) => setState(() => _received.add('$message')),                 // (5)
      onError: (Object e) => setState(() => _error = e),                      // (3)
    );
    _channel.ready.then(
      (_) { if (mounted) setState(() => _ready = true); },
      onError: (Object e) { if (mounted) setState(() => _error = e); },       // (3)
    );
  }

  void _send() {
    if (!_ready || _controller.text.isEmpty) return;                           // (4)
    _channel.sink.add(_controller.text);
    _controller.clear();
  }

  @override
  void dispose() {
    _subscription.cancel();
    _channel.sink.close(ws_status.normalClosure);                              // (6) client chỉ gửi 1000 hoặc 3000–4999
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(_ready ? 'Đã kết nối' : 'Đang kết nối...')),
      body: Column(
        children: [
          if (_error != null) Text('Không kết nối được: $_error'),
          Expanded(
            child: ListView(children: [for (final m in _received) ListTile(title: Text(m))]),
          ),
          TextField(controller: _controller, onSubmitted: (_) => _send()),
        ],
      ),
    );
  }
}
```

Chuyển thể từ cookbook [Communicate with WebSockets](https://docs.flutter.dev/cookbook/networking/web-sockets); phần thêm: chờ `ready`, `onError`, danh sách `_received`, close code `normalClosure`.

**Kết quả:** gõ "Xin chào" và gửi, danh sách hiện "Xin chào" do server echo trả về (server này cũng gửi một dòng chào khi vừa kết nối, nên message đầu tiên không phải của bạn). Tắt mạng rồi mở màn hình: tiêu đề giữ "Đang kết nối..." và dòng lỗi hiện `WebSocketChannelException`.

Cookbook gốc dùng `StreamBuilder(stream: _channel.stream)`: chạy được, nhưng chỉ giữ message cuối, và không thêm được `StreamBuilder` thứ hai trên cùng stream (Sai lầm 1).

### 3. Đưa WebSocket vào kiến trúc: service, repository, ViewModel

Ví dụ trên để channel sống trong `State` của màn hình. App thật không làm vậy, vì ba lý do: kết nối phải sống lâu hơn một màn hình (badge số tin chưa đọc ở tab bar cũng cần nó), logic reconnect không nên nằm trong widget, và cần test được mà không có server thật.

Vị trí hợp lý theo [hướng dẫn kiến trúc chính thức](https://docs.flutter.dev/app-architecture/guide), giống cách REST được tổ chức ở [5.1.1](http_rest_dio.md):

- **Service** (`ChatSocketService`) sở hữu `WebSocketChannel`: mở, đóng, reconnect, encode/decode JSON thành các kiểu sự kiện có tên. Nó là nơi **duy nhất** listen `channel.stream`, rồi phát lại qua một `StreamController.broadcast()` cho nhiều người nghe. Trạng thái kết nối đưa ra bằng một `ValueNotifier`.
- **Repository** (`ChatRepository`) kết hợp service với REST: lịch sử và đồng bộ lại đi qua HTTP, tin mới đi qua socket.
- **ViewModel** (`ChangeNotifier` + `Command` như [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)) nghe sự kiện, giữ danh sách message, `notifyListeners()`.

Message trên socket là JSON có trường `type`; service đổi chúng thành một **sealed class** để ViewModel dùng `switch` đầy đủ (xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)). Phân tích JSON thành model chi tiết (viết tay hay `json_serializable`) thuộc [5.1.2 JSON Serialization and Codegen](json_serialization_codegen.md); ở đây chỉ dùng mức tối thiểu.

Với người đã dùng `rxdart`, `BehaviorSubject` thay được cặp `StreamController.broadcast` + `ValueNotifier` (xem [4.2.5 RxDart and Reactive Streams](../../session_04/state/rxdart_reactive_streams.md)); bài này giữ thư viện chuẩn.

### 4. Heartbeat: phát hiện kết nối đã chết

Một kết nối WebSocket không tự báo khi nó chết. Điện thoại vào thang máy, đổi mạng, NAT của nhà mạng xoá bảng ánh xạ sau vài phút im lặng: trong các trường hợp này không có frame close nào, không có TCP reset nào tới được app. `stream` vẫn mở, `closeCode` vẫn `null`, và app tin rằng nó đang online trong khi mọi tin nhắn mới đều mất.

**Heartbeat** là gửi tín hiệu định kỳ và coi im lặng quá lâu là chết. Có hai tầng để làm:

- **Tầng giao thức (ping/pong frame).** `IOWebSocketChannel.connect(pingInterval: ...)` bật ping của `dart:io WebSocket`: cứ mỗi `pingInterval` gửi một ping; không nhận pong trong khoảng đó thì coi kết nối đã mất và đóng với `goingAway`, `stream` phát `done`. Ưu điểm: server không phải làm gì, mọi server tuân thủ RFC đều tự trả pong. Nhược điểm: chỉ có trên `dart:io`; trình duyệt không cho JavaScript gửi ping frame.
- **Tầng ứng dụng.** Gửi message `{"type":"ping"}` và chờ `{"type":"pong"}`, hoặc server tự gửi heartbeat và client đặt timeout cho khoảng im lặng (`stream.timeout(...)`). Chạy được trên mọi nền tảng, đo được cả việc server còn xử lý message chứ không chỉ còn giữ TCP. `graphql-transport-ws` có sẵn message `ping`/`pong` cho việc này.

Chọn khoảng heartbeat là đánh đổi: ngắn thì phát hiện nhanh nhưng đánh thức radio di động thường xuyên (tốn pin); dài thì có thể vượt timeout NAT. Khoảng 20–30 giây là con số hay gặp (client `graphql` đặt mặc định 30 giây). Trên mobile, heartbeat chỉ có ý nghĩa khi app ở foreground; phần 6 đóng kết nối khi app vào background.

### 5. Reconnect: exponential backoff và jitter

Khi kết nối mất (stream `done` không phải do mình đóng, `ready` lỗi, heartbeat hết hạn), app phải mở lại. Hai cách sai phổ biến:

- **Reconnect ngay lập tức trong vòng lặp.** Server đang khởi động lại thì mỗi lần thử thất bại trong vài mili giây, app thử lại hàng trăm lần mỗi giây, đốt pin và CPU.
- **Reconnect sau một khoảng cố định.** Server deploy lại làm 100.000 client mất kết nối cùng một giây; tất cả cùng thử lại sau đúng 5 giây, và server vừa lên đã nhận một cú đánh đồng loạt (**thundering herd**). Nhiều client thất bại lần nữa, lại thử lại cùng lúc.

**Exponential backoff** tăng khoảng chờ theo cấp số nhân sau mỗi lần thất bại: `base × 2^attempt`, chặn trên bởi `max`. **Jitter** thêm ngẫu nhiên để các client tách nhau ra. Biến thể **full jitter** được AWS phân tích trong bài [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) chọn khoảng chờ ngẫu nhiên đều trong `[0, min(max, base × 2^attempt)]`: tổng số lần thử và thời gian hoàn tất của cả đám client đều tốt hơn backoff không jitter.

| Lần thử (`attempt`) | Trần `min(30 s, 1 s × 2^attempt)` | Khoảng chờ full jitter |
|---|---|---|
| 0 | 1 s | ngẫu nhiên 0–1 s |
| 1 | 2 s | 0–2 s |
| 3 | 8 s | 0–8 s |
| 5 trở đi | 30 s | 0–30 s |

Kết nối thành công thì đặt `attempt` về 0. Close code quyết định có thử lại không: `1000` do chính app đóng thì dừng; `1008` hoặc code auth riêng (`4401`, `4403`) thì **không** thử lại mù quáng mà làm mới token một lần (theo [5.1.3](authentication_tokens.md)) hoặc báo đăng xuất; còn lại (`1001`, `1006`, `1011`, lỗi mạng) thì backoff.

#### Ví dụ: trạng thái của một kết nối tự nối lại

**Bài toán:** một service giữ kết nối tới server thông báo, đưa ra trạng thái `connecting`, `connected`, `reconnecting`, `offline` để UI hiện banner "Đang kết nối lại...", và tự nối lại theo full jitter.

**Luồng chạy:**

1. `start()` đặt cờ "muốn kết nối" và mở channel: trạng thái `connecting`.
2. `ready` xong: `connected`, đặt `attempt = 0`.
3. Stream `done` hoặc `ready` lỗi khi vẫn muốn kết nối: tính khoảng chờ theo full jitter, tăng `attempt`, trạng thái `reconnecting`, hẹn `Timer`.
4. `Timer` hết: mở lại, quay về bước 2 hoặc 3.
5. Close code thuộc nhóm auth/policy: dừng, `offline`, báo cho tầng trên.
6. `stop()` (đăng xuất, app vào background): huỷ timer, đóng channel, `offline`.

```mermaid
stateDiagram-v2
    [*] --> offline
    offline --> connecting: (1) start
    connecting --> connected: (2) ready xong
    connecting --> reconnecting: (3) ready lỗi
    connected --> reconnecting: (3) stream done
    reconnecting --> connecting: (4) Timer hết hạn
    connected --> offline: (5) close 1008 hoặc 4401
    connected --> offline: (6) stop
    reconnecting --> offline: (6) stop
```

```dart
// lib/data/services/backoff.dart
import 'dart:math';

/// (3) Full jitter: chờ ngẫu nhiên trong [0, min(max, base * 2^attempt)].
Duration backoffDelay(
  int attempt, {
  Duration base = const Duration(seconds: 1),
  Duration max = const Duration(seconds: 30),
  Random? random,
}) {
  final exponential = base.inMilliseconds * (1 << attempt.clamp(0, 16)); // chặn để không tràn số
  final cap = min(max.inMilliseconds, exponential);
  return Duration(milliseconds: (random ?? Random()).nextInt(cap + 1));
}
```

Phần còn lại của service (bước 1, 2, 4, 5, 6) nằm trong ví dụ đầy đủ ở mục Ví dụ thực tế, vì nó cần thêm đồng bộ lại ở phần 6.

**Kết quả:** `backoffDelay(0)` trả trong khoảng 0–1000 ms, `backoffDelay(10)` không quá 30 000 ms. Test được bằng `Random(42)` cố định, không cần server.

### 6. Đồng bộ lại sau reconnect và vòng đời app

Reconnect chỉ khôi phục **kênh**, không khôi phục **dữ liệu**. Mọi message server gửi trong lúc mất kết nối đã mất; server WebSocket thông thường không lưu lại để gửi bù. Vì vậy mỗi lần `connected` (kể cả lần đầu), client phải **đồng bộ lại** (resync):

1. Client nhớ mốc cuối cùng đã nhận: một số thứ tự `seq` tăng dần do server gán, hoặc `id`/timestamp của message cuối.
2. Khi kết nối mở lại, gọi REST `GET /rooms/42/messages?afterSeq=<mốc>` để lấy phần bị lỡ.
3. Gộp kết quả với message đang tới qua socket, **khử trùng lặp theo khoá** (`seq` hoặc `id`): một message có thể tới qua cả hai đường nếu nó được gửi đúng lúc resync đang chạy.

Không có mốc thứ tự thì không resync chính xác được, nên đây là yêu cầu thiết kế với backend: mọi sự kiện realtime cần một khoá tăng dần hoặc ít nhất một `id` duy nhất kèm thời điểm. Ý tưởng giống `Last-Event-ID` của SSE (xem So sánh).

**Vòng đời app.** Trên iOS, app ở background bị treo sau thời gian ngắn và kết nối mạng của nó không được đảm bảo; Android có Doze và giới hạn mạng nền. Giữ WebSocket mở trong background vừa không đáng tin vừa tốn pin, và thông báo khi app không mở là việc của push notification (FCM/APNs, xem [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md)). Cách thông dụng:

- App rời foreground: đóng kết nối chủ động với `1000 normalClosure` (client không gửi được `1001`, xem phần 1), dừng reconnect.
- App quay lại foreground: mở lại, và **resync** như trên.

Flutter có [`AppLifecycleListener`](https://api.flutter.dev/flutter/widgets/AppLifecycleListener-class.html) (từ 3.13) với các callback `onHide`, `onShow`, `onPause`, `onResume`, `onStateChange`. `onPause` ứng với trạng thái `paused` (app không còn hiển thị, có thể bị treo bất cứ lúc nào); `onHide` tới sớm hơn một bước ở trạng thái `hidden`. Phần Ví dụ thực tế dùng `onPause`/`onResume`.

Có thể thêm `connectivity_plus` để thử lại ngay khi mạng quay về, nhưng đừng dùng nó để quyết định "có mạng": có Wi-Fi không có nghĩa là tới được server.

### 7. GraphQL: schema, type và ba loại operation

Chuyển sang trục hình dạng. GraphQL bắt đầu từ **schema**: server công bố tập **type** và quan hệ giữa chúng bằng SDL (Schema Definition Language). Trích rút gọn từ [schema công khai của GitHub GraphQL API](https://docs.github.com/en/graphql/overview/public-schema):

```graphql
# Trích rút gọn từ schema.docs.graphql của GitHub, chỉ giữ field bài dùng.
interface Starrable {
  id: ID!
  stargazerCount: Int!
  viewerHasStarred: Boolean!
}

type Repository implements Node & Starrable {
  id: ID!
  name: String!
  description: String
  stargazerCount: Int!
  viewerHasStarred: Boolean!
}

type User implements Node {
  id: ID!
  login: String!
  repositories(first: Int, after: String, orderBy: RepositoryOrder): RepositoryConnection!
}

type RepositoryConnection {
  nodes: [Repository]
  pageInfo: PageInfo!
  totalCount: Int!
}

type PageInfo {
  endCursor: String
  hasNextPage: Boolean!
}

type Query {
  viewer: User!
}

type Mutation {
  addStar(input: AddStarInput!): AddStarPayload
}
```

`!` là non-null; `[Repository]` là list; field có thể nhận **argument** (`first`, `after`). Schema là hợp đồng có kiểu giữa client và server, đóng vai trò của OpenAPI với REST nhưng bắt buộc: server từ chối mọi document không hợp lệ với schema trước khi chạy.

Client gửi một **operation**, một trong ba loại:

- **`query`**: đọc dữ liệu. Tương đương `GET`, nhưng một query có thể đi qua nhiều quan hệ (viewer → repositories → nodes) trong một request.
- **`mutation`**: ghi dữ liệu, rồi trả về dữ liệu sau khi ghi theo lựa chọn field của client.
- **`subscription`**: đăng ký nhận một **luồng** kết quả, mỗi khi sự kiện xảy ra ở server. Spec yêu cầu mỗi subscription chỉ có **một root field**. Transport cho subscription không nằm trong spec GraphQL; thực tế gần như luôn là WebSocket (phần 13).

```graphql
query ViewerRepositories($first: Int!) {
  viewer {
    login
    repositories(first: $first) {
      nodes { id name stargazerCount }
    }
  }
}
```

Server trả JSON **đúng hình dạng** đó, không hơn không kém:

```json
{
  "data": {
    "viewer": {
      "login": "octocat",
      "repositories": { "nodes": [{ "id": "R_kgDOA", "name": "hello-world", "stargazerCount": 42 }] }
    }
  }
}
```

Đây là lời giải cho over-fetching và under-fetching: màn hình cần field nào thì hỏi field đó, cần đi qua bao nhiêu quan hệ cũng chỉ một round trip.

**Qua HTTP**, GraphQL thường là **một endpoint** (`POST https://api.github.com/graphql`) với body JSON `{"query": "...", "variables": {...}, "operationName": "..."}`. Hệ quả cần nhớ:

- **HTTP status không còn nói lên kết quả.** Response có thể là `200` kèm `errors` (phần 11).
- **HTTP cache theo URL không dùng được** cho `POST`; cache chuyển vào client (phần 10).
- **Chi phí một request không còn cố định**: một query lồng sâu có thể rất đắt. Server áp giới hạn (GitHub tính "rate limit theo điểm" và bắt buộc `first`/`last` từ 1 tới 100 trên connection).

**Introspection**: schema tự mô tả được qua query đặc biệt `__schema`, `__type`, và mỗi object có field `__typename` cho biết type cụ thể của nó. Codegen (phần 9) và normalized cache (phần 10) đều dựa vào đây.

### 8. Client GraphQL trong Dart: chọn client nào

Về nguyên tắc, GraphQL qua HTTP chỉ là `http.post` với một chuỗi JSON. Thư viện client đáng dùng khi bạn cần ba thứ: **cache chuẩn hoá**, **model có kiểu sinh từ schema**, và **subscription**. Tình trạng các lựa chọn trên pub.dev tại thời điểm viết (11/2026):

| Package | Bản mới nhất | Publisher | Vai trò | Nhận xét |
|---|---|---|---|---|
| [`graphql`](https://pub.dev/packages/graphql) / [`graphql_flutter`](https://pub.dev/packages/graphql_flutter) | 5.2.4 / 5.3.0 (3/2026) | `zino.company` | Client Dart thuần + widget `Query`, `Mutation`, `Subscription` | Phổ biến nhất (repo `zino-hofmann/graphql-flutter`, ~3,3k sao); 5.2.0 ra năm 2025 sau ba năm beta |
| [`graphql_codegen`](https://pub.dev/packages/graphql_codegen) | 3.0.2 (7/2026) | `heft.app` | Sinh class có kiểu và extension cho `graphql`/`graphql_flutter` | Phát hành đều; README của `graphql` chỉ thẳng sang package này cho codegen |
| [`ferry`](https://pub.dev/packages/ferry) + [`ferry_generator`](https://pub.dev/packages/ferry_generator) | 0.16.1+2 (1/2025) + 0.12.0+6 (10/2026) | `gql-dart.dev` | Client "codegen-first" kiểu Apollo, dùng `built_value` | Generator còn cập nhật, lõi client đứng yên gần hai năm |
| [`artemis`](https://pub.dev/packages/artemis) | 7.13.1 (10/2023) | `borges.dev` | Codegen | Đã đánh dấu **discontinued** trên pub.dev; bản cuối phụ thuộc `build` 2, `source_gen` 1, `http` 0.13 nên xung đột với toolchain `build_runner` hiện tại |

Bài chọn **`graphql` (lõi Dart thuần) + `graphql_codegen`**: cặp được bảo trì gần đây nhất, có đủ normalized cache, link chain, subscription với cả hai subprotocol, và example chính thức dùng **GitHub GraphQL API** thật. Dùng lõi `graphql` thay vì widget của `graphql_flutter` để đặt client trong repository và giữ UI theo ViewModel như [Session 04](../../session_04/index.md); widget `Query`/`Mutation` tiện cho prototype nhưng kéo GraphQL vào cây widget. Cả `graphql` và `ferry` đều dựa trên hệ sinh thái chung [`gql`](https://pub.dev/packages/gql) (parser, `Link`), nên phần lớn khái niệm dưới đây dùng được cho `ferry`.

**Link chain.** `GraphQLClient` cần hai thứ: `cache` và `link`. **Link** là một chuỗi bộ xử lý request, mỗi link có thể sửa request rồi chuyển cho link sau, link cuối (**terminating link**: `HttpLink`, `WebSocketLink`) thật sự gửi đi. Đây là cùng ý tưởng với chuỗi interceptor của Dio ở [5.1.1](http_rest_dio.md) hay OkHttp `Interceptor`:

- `AuthLink(getToken: ...)` gắn header `Authorization` cho mỗi request.
- `HttpLink(url)` gửi `POST` và đọc response.
- `Link.split(điều kiện, linkA, linkB)` rẽ nhánh: subscription đi `WebSocketLink`, phần còn lại đi HTTP. Hai terminating link mà không `split` thì link phía sau không bao giờ được gọi.

```dart
// lib/data/services/github_graphql_client.dart
import 'package:graphql/client.dart';

/// Client cho GitHub GraphQL API. [readToken] đọc token đã lưu (xem 5.1.3).
GraphQLClient buildGithubClient(Future<String?> Function() readToken) {
  final link = AuthLink(getToken: () async => 'Bearer ${await readToken()}')
      .concat(HttpLink('https://api.github.com/graphql'));
  return GraphQLClient(
    link: link,
    cache: GraphQLCache(), // mặc định InMemoryStore: chỉ trong bộ nhớ
  );
}
```

Chuyển thể từ `graphql` [example/lib/main.dart](https://github.com/zino-hofmann/graphql-flutter/blob/main/packages/graphql/example/lib/main.dart) (`getGithubGraphQLClient`); phần thêm: `AuthLink` đọc token qua hàm thay vì hằng số.

GitHub GraphQL API yêu cầu token cho mọi request. Để thử nhanh, tạo personal access token và đọc qua `--dart-define`; **không** nhúng token vào bản phát hành. App thật lấy token qua OAuth như [5.1.3](authentication_tokens.md). Muốn thử GraphQL không cần token, `https://countries.trevorblades.com/graphql` là một API công khai trả dữ liệu quốc gia.

### 9. Codegen từ schema và file .graphql

Example chính thức của `graphql` đọc kết quả như sau:

```dart
final repositories = result.data!['viewer']['repositories']['nodes'] as List<dynamic>;
```

Mỗi chỗ `['...']` là một chuỗi gõ tay không được kiểm tra: đổi tên field trong query, sai chính tả, hoặc server đổi schema thì lỗi chỉ lộ ra lúc chạy. Vì GraphQL có schema đầy đủ, ta sinh được class Dart **đúng hình dạng của từng operation**, giống `json_serializable` ở [5.1.2](json_serialization_codegen.md) nhưng không cần viết model tay: model sinh từ chính query.

`graphql_codegen` là một builder của `build_runner`:

1. Đặt **schema** (file SDL) trong `lib/`, ví dụ `lib/data/github/schema.graphql`. Với GitHub, tải `schema.docs.graphql` từ trang Public schema; với server khác, chạy introspection hoặc lấy từ backend.
2. Viết mỗi operation vào một file `.graphql` cạnh nơi dùng.
3. Bật client `graphql` trong `build.yaml` để sinh cả extension gọi operation.
4. Chạy `dart run build_runner build` (hoặc `watch`): mỗi `x.graphql` sinh `x.graphql.dart`.

```yaml
# pubspec.yaml (trích)
dependencies:
  graphql: ^5.2.4
dev_dependencies:
  build_runner: ^2.9.0 # graphql_codegen 3 cần build 4
  graphql_codegen: ^3.0.2
```

```yaml
# build.yaml
targets:
  $default:
    builders:
      graphql_codegen:
        options:
          clients:
            - graphql
```

```graphql
# lib/data/github/viewer_repositories.graphql
query ViewerRepositories($first: Int!, $after: String) {
  viewer {
    id
    login
    repositories(first: $first, after: $after, orderBy: { field: UPDATED_AT, direction: DESC }) {
      nodes {
        id
        name
        description
        stargazerCount
        viewerHasStarred
      }
      pageInfo {
        endCursor
        hasNextPage
      }
    }
  }
}
```

Từ file này, builder sinh (tên theo quy ước `<Loại>$<TênOperation>$<đường dẫn field>`):

- `Query$ViewerRepositories`, `Query$ViewerRepositories$viewer`, `Query$ViewerRepositories$viewer$repositories$nodes`: class bất biến có `fromJson`, `toJson`, `copyWith`, field nullable đúng như schema (`description` là `String?`, `name` là `String`).
- `Variables$Query$ViewerRepositories(first: 20, after: null)`: biến có kiểu, `first` bắt buộc vì `Int!`.
- `Options$Query$ViewerRepositories`, `WatchOptions$...`, `FetchMoreOptions$...`: `QueryOptions` đã gắn sẵn document và hàm parse.
- Extension trên `GraphQLClient`: `query$ViewerRepositories(...)`, `watchQuery$ViewerRepositories(...)`, `readQuery$...`, `writeQuery$...`. Mutation có `mutate$X`, subscription có `subscribe$X`.

Kết quả có `result.parsedData` kiểu `Query$ViewerRepositories?` thay cho `Map<String, dynamic>`. Mặc định `addTypename: true`: builder tự chèn `__typename` vào mọi selection set của document gửi đi, điều kiện cần cho normalized cache ở phần sau.

Với schema lớn như GitHub (khoảng 1,6 MB SDL), `schema.graphql.dart` sinh ra cũng rất lớn (mọi enum, input type) và build chậm hơn; đó là chi phí của việc có kiểu cho cả `input` lẫn enum.

### 10. Normalized cache và cache policy

Màn danh sách và màn chi tiết cùng hiển thị repository `hello-world` (42 sao); người dùng gắn sao ở màn chi tiết. Với cache theo request (như HTTP cache), hai màn là hai response độc lập, nên danh sách vẫn hiện 42 cho tới khi tải lại.

**Normalized cache** (cache chuẩn hoá) không lưu response nguyên khối mà tách thành **bản ghi theo từng object**, khoá là **`__typename` + `id`**; chỗ object xuất hiện trong response được thay bằng **tham chiếu** tới bản ghi. `GraphQLCache` của `graphql` làm việc này qua package `normalize` (cùng hệ `gql-dart`), hàm tạo khoá mặc định tương đương:

```dart
String? dataIdFromObject(Map<String, Object?> data) {
  final typename = data['__typename'];
  if (typename == null) return null;
  final id = data['id'] ?? data['_id'];
  return id == null ? null : '$typename:$id';
}
```

Response của `ViewerRepositories` sau khi chuẩn hoá trông như sau (minh hoạ, khoá field có argument thực tế kèm giá trị argument):

```json
{
  "Query": { "viewer": { "$ref": "User:U_kgDOB" } },
  "User:U_kgDOB": {
    "__typename": "User", "id": "U_kgDOB", "login": "octocat",
    "repositories({\"first\":20})": {
      "nodes": [{ "$ref": "Repository:R_kgDOA" }],
      "pageInfo": { "endCursor": "Y3Vyc29yOjE=", "hasNextPage": true }
    }
  },
  "Repository:R_kgDOA": {
    "__typename": "Repository", "id": "R_kgDOA", "name": "hello-world",
    "stargazerCount": 42, "viewerHasStarred": false
  }
}
```

`RepositoryConnection` và `PageInfo` không có `id` nên nằm lồng trong bản ghi cha. Mọi query, mutation hay subscription trả về `Repository:R_kgDOA`, ở bất kỳ vị trí nào trong cây, đều **ghi vào cùng một bản ghi**. Mỗi `ObservableQuery` (tạo bằng `watchQuery`) đọc lại kết quả của nó từ cache khi bản ghi liên quan đổi và **phát lại (rebroadcast)** qua `stream`.

**Luồng chạy của cache:**

1. Response từ link đi vào cache.
2. Cache duyệt response theo document, tính khoá `__typename:id` cho từng object.
3. Object có khoá được gộp (merge) vào bản ghi tương ứng; vị trí cũ thay bằng tham chiếu.
4. Object không có khoá được lưu lồng trong bản ghi cha.
5. Cache báo cho các `ObservableQuery` đang theo dõi.
6. Mỗi query đọc lại cây kết quả của mình từ bản ghi (denormalize) và phát qua `stream` nếu dữ liệu đổi.

```mermaid
flowchart LR
    R["(1) Response từ HttpLink"] --> N["(2) Tính khoá __typename:id"]
    N --> M["(3) Merge vào bản ghi Repository:R_kgDOA"]
    N --> E["(4) Object không id: lồng trong bản ghi cha"]
    M --> B["(5) Báo các ObservableQuery"]
    E --> B
    B --> L["(6) Màn danh sách đọc lại, phát stream"]
    B --> D["(6) Màn chi tiết đọc lại, phát stream"]
```

Điều kiện để chuẩn hoá chạy: **mọi object cần chia sẻ phải được query kèm `id` và `__typename`**. `graphql_codegen` tự thêm `__typename`; còn `id` thì phải tự chọn trong query. Thiếu `id`, object bị lưu lồng và mutation không cập nhật được nó. Với fragment trên interface/union (`... on Repository`), cache còn cần bản đồ `possibleTypes` (type trừu tượng → type cụ thể), mà `graphql_codegen` sinh được từ schema.

**Fetch policy** quyết định một operation lấy kết quả từ đâu:

| `FetchPolicy` | Hành vi | Mặc định cho |
|---|---|---|
| `cacheFirst` | Có trong cache thì trả cache, không thì gọi mạng | `query` |
| `cacheAndNetwork` | Trả cache ngay (nếu có), rồi gọi mạng và phát kết quả mới | `watchQuery` |
| `networkOnly` | Luôn gọi mạng, ghi vào cache | `mutate`, `watchMutation`, `subscribe` |
| `noCache` | Luôn gọi mạng, không ghi cache | |
| `cacheOnly` | Chỉ đọc cache, không có thì lỗi | |

`cacheAndNetwork` cho màn hình hiển thị ngay dữ liệu cũ rồi cập nhật, thường là lựa chọn đúng cho màn danh sách. Cache mặc định chỉ trong bộ nhớ (`InMemoryStore`); `HiveStore` lưu xuống đĩa để mở app offline vẫn có dữ liệu (lưu trữ cục bộ là [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md)).

#### Ví dụ: gắn sao một repository, danh sách tự cập nhật

**Bài toán:** example chính thức của `graphql` có mutation `AddStar` cho GitHub. Ta dùng nó để thấy normalized cache: màn danh sách đang theo dõi `ViewerRepositories` bằng `watchQuery`; gắn sao một repository thì số sao và biểu tượng trong danh sách đổi theo **mà không gọi lại query danh sách**.

**Luồng chạy:**

1. Màn danh sách tạo `watchQuery$ViewerRepositories` với `fetchResults: true`; listen `stream`.
2. Kết quả về, cache lưu bản ghi `Repository:R_kgDOA` với `viewerHasStarred: false`.
3. Người dùng bấm sao: gọi `mutate$AddStar(starrableId: 'R_kgDOA')`.
4. Mutation chọn lại `id`, `stargazerCount`, `viewerHasStarred` của `starrable`; server trả `__typename: "Repository"` (do codegen thêm) cùng các field đó.
5. Cache chuẩn hoá response mutation, ghi đè vào **cùng** bản ghi `Repository:R_kgDOA`.
6. `ObservableQuery` của danh sách nhận báo, đọc lại và phát kết quả mới qua `stream`; ViewModel `notifyListeners()`.

```mermaid
sequenceDiagram
    participant VM as RepoListViewModel
    participant Q as ObservableQuery
    participant C as GraphQLCache
    participant GH as api.github.com
    VM->>Q: (1) watchQuery, listen stream
    Q->>GH: (1) query ViewerRepositories
    GH-->>C: (2) data, lưu Repository:R_kgDOA
    C-->>Q: (2) kết quả lần đầu
    VM->>GH: (3) mutate AddStar
    GH-->>C: (4) starrable id, stargazerCount 43, viewerHasStarred true
    C->>C: (5) merge vào Repository:R_kgDOA
    C-->>Q: (6) rebroadcast
    Q-->>VM: (6) stream phát danh sách mới
```

```graphql
# lib/data/github/add_star.graphql
mutation AddStar($starrableId: ID!) {
  addStar(input: { starrableId: $starrableId }) {
    starrable {
      id               # (4) bắt buộc để cache biết đây là object nào
      stargazerCount
      viewerHasStarred
    }
  }
}
```

```dart
// lib/data/repositories/github_repo_repository.dart (trích)
import 'package:graphql/client.dart';

import '../github/add_star.graphql.dart';
import '../github/viewer_repositories.graphql.dart';

ObservableQuery<Query$ViewerRepositories> watchRepositories(GraphQLClient client) {
  return client.watchQuery$ViewerRepositories(                    // (1)
    WatchOptions$Query$ViewerRepositories(
      variables: Variables$Query$ViewerRepositories(first: 20),
      fetchPolicy: FetchPolicy.cacheAndNetwork,
      fetchResults: true, // mặc định false: không có dòng này thì không có request nào
    ),
  );
}

Future<bool?> addStar(GraphQLClient client, String repositoryId) async {
  final result = await client.mutate$AddStar(                     // (3)
    Options$Mutation$AddStar(
      variables: Variables$Mutation$AddStar(starrableId: repositoryId),
    ),
  );
  // (5)(6) không cần làm gì thêm: cache đã cập nhật Repository:<id>, danh sách tự phát lại.
  return result.parsedData?.addStar?.starrable?.viewerHasStarred;
}
```

Chuyển thể từ `graphql` [example/lib/main.dart](https://github.com/zino-hofmann/graphql-flutter/blob/main/packages/graphql/example/lib/main.dart) (`readRepositories`, `starRepository`); phần thêm: dùng code sinh bởi `graphql_codegen`, `watchQuery` thay `query`, chọn `id` và `stargazerCount` trong `starrable` (bản gốc chỉ chọn `viewerHasStarred` nên cache không gộp được vào bản ghi repository).

**Kết quả:** gắn sao một repository trong danh sách, biểu tượng sao và số sao đổi gần như ngay khi mutation trả về; network log chỉ có đúng một request `AddStar`, không có request `ViewerRepositories` thứ hai. Xoá `id` khỏi `add_star.graphql`, chạy lại build: mutation vẫn thành công trên GitHub nhưng danh sách giữ nguyên số cũ.

### 11. Lỗi trong GraphQL: request error, execution error, partial data

GraphQL tách lỗi khỏi HTTP status. [Spec](https://spec.graphql.org/September2026/#sec-Errors) định nghĩa hai loại lỗi trong mảng `errors` của response:

- **Request error**: lỗi trước khi chạy (document sai cú pháp, không khớp schema, biến sai kiểu). Response **không có** `data`.
- **Execution error** (các bản spec cũ gọi là *field error*): lỗi khi resolve **một field** cụ thể. Field đó thành `null`, có `path` chỉ vị trí lỗi, **các field anh em vẫn chạy**: response có cả `data` (một phần) và `errors`. Nếu field lỗi là non-null (`!`), `null` lan lên tới cha nullable gần nhất.

```json
{
  "data": {
    "viewer": {
      "login": "octocat",
      "repositories": { "nodes": [{ "id": "R_kgDOA", "name": "hello-world", "description": null }] }
    }
  },
  "errors": [
    {
      "message": "Description could not be loaded.",
      "path": ["viewer", "repositories", "nodes", 0, "description"],
      "locations": [{ "line": 8, "column": 9 }]
    }
  ]
}
```

Đây là **partial data**: một phần màn hình hiện được. Ngoài ra còn lỗi tầng transport (mất mạng, timeout, HTTP 401/500) không phải lỗi GraphQL. `graphql` gom cả hai vào `QueryResult.exception` kiểu `OperationException`:

- `exception.graphqlErrors`: `List<GraphQLError>` từ mảng `errors` (có `message`, `path`, `locations`, `extensions`).
- `exception.linkException`: lỗi transport, ví dụ `NetworkException`, `ServerException` (response không parse được hoặc status lỗi).

**Error policy** quyết định cách xử lý `data` khi có `errors`:

| `ErrorPolicy` | `data` khi có `errors` | `exception` |
|---|---|---|
| `none` (mặc định) | Bị bỏ, coi như lỗi mạng | Có |
| `ignore` | Giữ | Bỏ qua lỗi GraphQL |
| `all` | Giữ và ghi cache | Có |

Mặc định `none` an toàn nhưng làm mất partial data. Màn hình chịu được dữ liệu thiếu (danh sách, feed) nên dùng `ErrorPolicy.all` và hiện cảnh báo nhỏ; màn hình mà dữ liệu thiếu dẫn tới hành động sai (xác nhận một thao tác không hoàn tác được) giữ `none`. Khi map sang `Result` của tầng repository, quy tắc là: **có `parsedData` thì `Ok`** (kèm danh sách cảnh báo nếu muốn), **không có thì `Error`** với `exception`.

`extensions` là chỗ server đặt mã lỗi máy đọc được (`"code": "UNAUTHENTICATED"`, `"FORBIDDEN"`). Dựa vào `extensions.code` để rẽ nhánh, không dựa vào chuỗi `message`.

### 12. Phân trang theo cursor: mô hình Connection

GitHub, và đa số API GraphQL lớn, phân trang theo **cursor** với mô hình **Connection** (từ đặc tả Relay, được [graphql.org](https://graphql.org/learn/pagination/) giới thiệu là cách thực hành tốt): field danh sách nhận `first` (số phần tử) và `after` (cursor của phần tử cuối trang trước), trả `nodes` (hoặc `edges { cursor node }`) cùng `pageInfo { endCursor hasNextPage }`.

So với phân trang theo `offset`/`page`, cursor không bị lệch khi danh sách thay đổi giữa hai lần tải (thêm một phần tử ở đầu không làm trang sau lặp lại phần tử cuối trang trước), và server tìm được vị trí bằng index thay vì đếm bỏ qua.

Trong `graphql`, `ObservableQuery.fetchMore(FetchMoreOptions(...))` gọi lại cùng document với biến mới, rồi để bạn **tự gộp** kết quả qua `updateQuery(previous, more)`. Bản gộp được ghi vào cache dưới biến của query gốc và phát lại qua `stream`, nên màn hình vẫn chỉ nghe một nguồn.

#### Ví dụ: tải thêm repository khi cuộn tới cuối

**Bài toán:** danh sách repository của người dùng có hàng trăm phần tử; tải 20 phần tử đầu, cuộn tới cuối thì tải 20 tiếp theo, nối vào cùng danh sách.

**Luồng chạy:**

1. Đọc `pageInfo` từ kết quả mới nhất; `hasNextPage` là `false` thì dừng.
2. Gọi `fetchMore` với `after: endCursor`.
3. `updateQuery` nối `nodes` mới vào sau `nodes` cũ và thay `pageInfo` bằng của trang mới.
4. Kết quả gộp được ghi cache và phát qua `stream` của cùng `ObservableQuery`.

```mermaid
flowchart TD
    A["(1) Đọc pageInfo của latestResult"] --> B{"hasNextPage?"}
    B -- không --> Z["Dừng, hết dữ liệu"]
    B -- có --> C["(2) fetchMore với after = endCursor"]
    C --> D["(3) updateQuery: nối nodes, thay pageInfo"]
    D --> E["(4) Ghi cache, stream phát danh sách dài hơn"]
```

```dart
// lib/data/repositories/github_repo_repository.dart (trích)
Future<void> loadMore(ObservableQuery<Query$ViewerRepositories> query) async {
  final page = query.latestResult?.parsedData?.viewer.repositories.pageInfo;    // (1)
  if (page == null || !page.hasNextPage) return;

  await query.fetchMore(
    FetchMoreOptions$Query$ViewerRepositories(
      variables: Variables$Query$ViewerRepositories(first: 20, after: page.endCursor), // (2)
      updateQuery: (previous, more) {                                            // (3)
        if (previous == null || more == null) return previous;
        final oldConnection = previous['viewer']['repositories'] as Map<String, dynamic>;
        final newConnection = more['viewer']['repositories'] as Map<String, dynamic>;
        return {
          ...previous,
          'viewer': {
            ...previous['viewer'] as Map<String, dynamic>,
            'repositories': {
              ...oldConnection,
              'nodes': [...oldConnection['nodes'] as List, ...newConnection['nodes'] as List],
              'pageInfo': newConnection['pageInfo'],
            },
          },
        };
      },
    ),
  );                                                                              // (4)
}
```

`updateQuery` làm việc trên `Map` thô (API của `graphql` không có bản có kiểu cho hàm gộp). Giữ hàm này nhỏ, một chỗ, có unit test.

**Kết quả:** cuộn tới cuối danh sách, 20 repository mới xuất hiện bên dưới, không giật về đầu; cuộn tiếp tới khi `hasNextPage` là `false` thì không còn request nào.

### 13. Subscription qua graphql-transport-ws

Subscription là nơi hai trục gặp nhau: client chọn hình dạng bằng GraphQL, server đẩy kết quả bằng WebSocket. Bên trong WebSocket cần một giao thức nữa để ghép nhiều operation trên một kết nối, xác thực, và kết thúc từng operation. Có hai giao thức, **dễ nhầm vì tên**:

| Subprotocol | Thư viện gốc | Tình trạng |
|---|---|---|
| `graphql-ws` | `subscriptions-transport-ws` của Apollo (2016) | Ngừng bảo trì (bản cuối 11/2021), npm đánh dấu deprecated |
| `graphql-transport-ws` | Thư viện `graphql-ws` (enisdenjo) | Giao thức hiện hành, Apollo Server, GraphQL Yoga, Hasura... dùng |

Tên thư viện mới (`graphql-ws`) trùng tên subprotocol cũ: đó là nguồn của rất nhiều cấu hình sai. Theo [PROTOCOL.md](https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md), mọi message là JSON có `type`:

**Luồng chạy của `graphql-transport-ws`:**

1. Handshake WebSocket với `Sec-WebSocket-Protocol: graphql-transport-ws`.
2. Client gửi `connection_init` (kèm `payload`, thường chứa token). Server phải nhận nó trong thời gian chờ, không thì đóng với `4408`.
3. Server gửi `connection_ack`. Gửi operation trước khi có ack thì bị đóng với `4401 Unauthorized`; server từ chối auth thì nên đóng với `4403 Forbidden`.
4. Client gửi `subscribe` với một `id` duy nhất và `payload` là `{query, variables}`. Trùng `id` đang chạy thì server đóng với `4409`.
5. Server gửi `next` (cùng `id`) mỗi khi có sự kiện; payload có dạng `{data, errors}` như response query.
6. Hai bên có thể gửi `ping`, bên kia trả `pong`: heartbeat ở tầng ứng dụng.
7. Client gửi `complete` để huỷ một subscription; server gửi `complete` khi luồng kết thúc, hoặc `error` nếu operation thất bại.

```mermaid
sequenceDiagram
    participant C as WebSocketLink
    participant S as GraphQL server
    C->>S: (1) Upgrade, Sec-WebSocket-Protocol graphql-transport-ws
    C->>S: (2) connection_init, payload authToken
    S-->>C: (3) connection_ack
    C->>S: (4) subscribe id 1, query onNotification
    S-->>C: (5) next id 1, data
    S-->>C: (5) next id 1, data
    C->>S: (6) ping
    S-->>C: (6) pong
    C->>S: (7) complete id 1
```

Trong `graphql`, `WebSocketLink` xử lý giao thức này. Hai chi tiết đọc từ source (`websocket_link.dart`, `websocket_client.dart`) quan trọng khi dùng thật:

- **Subprotocol mặc định là `GraphQLProtocol.graphqlWs`, tức giao thức cũ.** Server hiện đại thì phải truyền `subProtocol: GraphQLProtocol.graphqlTransportWs`, không thì server từ chối handshake hoặc đóng kết nối ngay, và subscription không bao giờ có dữ liệu.
- **Reconnect mặc định là khoảng cố định** `delayBetweenReconnectionAttempts` (5 giây). Callback `onConnectionLost(code, reason)` trả về `Duration` cho lần thử kế tiếp, đó là chỗ cắm `backoffDelay` của phần 5 và xử lý `4401`/`4403` (làm mới token rồi trả `Duration.zero`). Sau khi nối lại, client **tự gửi lại `subscribe`** cho các subscription đang mở, nhưng sự kiện xảy ra trong lúc mất kết nối không được gửi bù: vẫn phải resync như phần 6, ví dụ `refetch()` các `watchQuery` liên quan.

```dart
// lib/data/services/notifications_graphql_client.dart
import 'package:graphql/client.dart';

import 'backoff.dart';

GraphQLClient buildNotificationsClient({
  required Uri httpUri,
  required Uri wsUri,
  required Future<String?> Function() readToken,
}) {
  var attempt = 0;
  final wsLink = WebSocketLink(
    wsUri.toString(),
    subProtocol: GraphQLProtocol.graphqlTransportWs,            // (1) không dùng mặc định cũ
    config: SocketClientConfig(
      initialPayload: () async => {'authToken': await readToken()}, // (2) payload của connection_init
      inactivityTimeout: const Duration(seconds: 30),           // (6) chu kỳ ping
      onConnectionLost: (code, reason) async {
        if (code == 4401 || code == 4403) {
          attempt = 0;
          return Duration.zero; // token đã được làm mới ở nơi khác (5.1.3), thử lại ngay
        }
        return backoffDelay(attempt++);                         // backoff + jitter
      },
    ),
  );

  final httpLink = AuthLink(getToken: () async => 'Bearer ${await readToken()}')
      .concat(HttpLink(httpUri.toString()));

  return GraphQLClient(
    link: Link.split((request) => request.isSubscription, wsLink, httpLink),
    cache: GraphQLCache(),
  );
}
```

Chuyển thể từ README của `graphql` (mục Subscriptions, "Refreshing headers", "Composing Links"); phần thêm: chọn `graphqlTransportWs`, nối `backoffDelay`. Để đặt lại `attempt` khi nối lại thành công, nghe `connectionState` của `SocketClient` (`wsLink.getSocketClient`). GitHub GraphQL API không có subscription, nên phần này giả định server của chính bạn, ví dụ schema có `subscription { notificationAdded { id title createdAt } }`.

## Deep Dive: bên trong một frame và vì sao client phải mask

Phần này cho người muốn hiểu vì sao WebSocket trông như vậy trên dây; bỏ qua vẫn dùng được mọi thứ phía trên.

Một frame theo RFC 6455 mục 5.2 bắt đầu bằng 2 byte header:

```text
 byte 0: FIN(1 bit) RSV1-3(3 bit) opcode(4 bit)
 byte 1: MASK(1 bit) payload len(7 bit)
 [2 hoặc 8 byte độ dài mở rộng nếu payload len = 126 hoặc 127]
 [4 byte masking key nếu MASK = 1]
 payload
```

- **FIN** = 1 ở frame cuối của một message; message dài gồm frame đầu (FIN = 0), các frame `continuation`, rồi frame cuối. Control frame không được chia, nên giới hạn 125 byte.
- **Độ dài** 7 bit: 0–125 là độ dài thật, 126 và 127 báo có thêm 2 hoặc 8 byte độ dài. Một message chat ngắn chỉ tốn 2 byte header (server gửi) hoặc 6 byte (client gửi), so với hàng trăm byte header của một request HTTP: lý do WebSocket rẻ cho nhiều message nhỏ.
- **RSV1–3** dành cho extension, ví dụ `permessage-deflate` (RFC 7692) đánh dấu payload nén.

**Mask.** Mọi frame từ client lên server **bắt buộc** được mask: client chọn 4 byte ngẫu nhiên mỗi frame và XOR payload với chúng; frame từ server xuống thì không mask. Đây không phải mã hoá (key nằm ngay trong frame). Mục đích là chống **cache poisoning** ở proxy trung gian cũ: không có mask, một trang web độc có thể gửi qua WebSocket các byte giống hệt một request HTTP, và proxy không hiểu WebSocket có thể cache "response" giả cho một URL thật. Key ngẫu nhiên do client chọn nên kẻ tấn công không kiểm soát được byte trên dây; vì thế key phải khó đoán (`web_socket_channel` 2.4.5 chuyển sang bộ sinh số ngẫu nhiên an toàn cho masking).

Mã hoá thật đến từ **`wss://`** (WebSocket trên TLS). `ws://` bị chặn giống HTTP cleartext (Android `usesCleartextTraffic`, iOS ATS) như ở [5.1.1](http_rest_dio.md); production luôn dùng `wss://`.

## Ví dụ thực tế

Phía GraphQL đã có ví dụ GitHub đầy đủ ở phần 10–13. Phần này ghép các kỹ thuật WebSocket ở phần 3–6 thành một màn hình hoàn chỉnh.

### Ví dụ: màn chat realtime có reconnect và đồng bộ lại

**Bài toán:** một phòng chat nhận tin mới qua WebSocket `wss://chat.example.com/ws` (server riêng của bạn; protocol JSON: server gửi `{"type":"message","seq":..,"id":..,"sender":..,"text":..}`, client gửi `{"type":"send","clientId":..,"text":..}`). Lịch sử và phần bị lỡ lấy qua REST `GET /rooms/{roomId}/messages?afterSeq=` như [5.1.1](http_rest_dio.md). Mất mạng, server deploy, app vào background đều không được làm mất tin.

**Luồng chạy:**

1. Màn hình mở: ViewModel gọi `socket.start()`; service mở `IOWebSocketChannel` kèm token và `pingInterval`.
2. `ready` xong: service phát `ChatConnected`.
3. ViewModel nhận `ChatConnected` thì **resync**: gọi REST lấy tin có `seq` lớn hơn `seq` cuối đang có.
4. Tin mới qua socket: service decode JSON thành `ChatMessageReceived`; ViewModel chèn vào `SplayTreeMap` theo `seq` (tự sắp xếp, tự khử trùng lặp với kết quả resync).
5. Kết nối mất (stream `done`, ping không có pong): service hẹn reconnect theo `backoffDelay`, trạng thái `reconnecting`, UI hiện banner.
6. Nối lại thành công: quay lại bước 2, nên tin bị lỡ được bù ở bước 3.
7. Close code `1008` hoặc `4401`: không thử lại, phát `ChatAuthFailed`.
8. App vào background (`onPause`): `socket.stop()` đóng với `1000`; quay lại (`onResume`): `socket.start()`, quay về bước 1.

```mermaid
sequenceDiagram
    participant UI as ChatScreen
    participant VM as ChatViewModel
    participant WS as ChatSocketService
    participant API as ChatApi (REST)
    UI->>VM: (1) mở màn hình
    VM->>WS: (1) start
    WS-->>VM: (2) ChatConnected
    VM->>API: (3) messagesSince(afterSeq)
    API-->>VM: (3) tin bị lỡ
    WS-->>VM: (4) ChatMessageReceived seq 57
    Note over WS: (5) stream done, chờ backoffDelay
    WS-->>VM: (6) ChatConnected lần nữa
    VM->>API: (6) resync từ seq 57
    UI->>VM: (8) onPause
    VM->>WS: (8) stop, close 1000
```

**Code:**

```dart
// lib/domain/chat_models.dart
class ChatMessage {
  const ChatMessage({required this.seq, required this.id, required this.sender, required this.text});

  final int seq;      // thứ tự tăng dần do server gán: khoá để resync và khử trùng lặp
  final String id;
  final String sender;
  final String text;

  static ChatMessage? tryParse(Object? json) => switch (json) {
        {'seq': int seq, 'id': String id, 'sender': String sender, 'text': String text} =>
          ChatMessage(seq: seq, id: id, sender: sender, text: text),
        _ => null,
      };
}

sealed class ChatEvent {
  const ChatEvent();
}

final class ChatConnected extends ChatEvent {
  const ChatConnected();
}

final class ChatMessageReceived extends ChatEvent {
  const ChatMessageReceived(this.message);
  final ChatMessage message;
}

final class ChatAuthFailed extends ChatEvent {
  const ChatAuthFailed();
}

enum ConnectionStatus { offline, connecting, connected, reconnecting }
```

```dart
// lib/data/services/chat_socket_service.dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

import 'package:flutter/foundation.dart';
import 'package:web_socket_channel/io.dart';
import 'package:web_socket_channel/status.dart' as ws_status;
import 'package:web_socket_channel/web_socket_channel.dart';

import '../../domain/chat_models.dart';
import 'backoff.dart';

typedef ChannelFactory = WebSocketChannel Function(Uri uri, String token);

class ChatSocketService {
  ChatSocketService({
    required Uri uri,
    required Future<String?> Function() readToken,
    ChannelFactory? connect,
    Random? random,
  })  : _uri = uri,
        _readToken = readToken,
        _connect = connect ?? _ioConnect,
        _random = random ?? Random();

  // (1) Mobile: header Authorization và heartbeat ở tầng giao thức. Test truyền factory giả.
  static WebSocketChannel _ioConnect(Uri uri, String token) => IOWebSocketChannel.connect(
        uri,
        headers: {'Authorization': 'Bearer $token'},
        pingInterval: const Duration(seconds: 25),
        connectTimeout: const Duration(seconds: 10),
      );

  final Uri _uri;
  final Future<String?> Function() _readToken;
  final ChannelFactory _connect;
  final Random _random;

  final connection = ValueNotifier(ConnectionStatus.offline);
  final _events = StreamController<ChatEvent>.broadcast();
  Stream<ChatEvent> get events => _events.stream;

  WebSocketChannel? _channel;
  StreamSubscription<Object?>? _subscription;
  Timer? _retryTimer;
  int _attempt = 0;
  bool _wanted = false;  // tầng trên có muốn kết nối không
  bool _opening = false;

  Future<void> start() async {
    _wanted = true;
    if (_channel != null || _opening || _retryTimer != null) return;
    await _open();
  }

  Future<void> _open() async {
    _retryTimer = null;
    _opening = true;
    connection.value = _attempt == 0 ? ConnectionStatus.connecting : ConnectionStatus.reconnecting;
    try {
      final token = await _readToken();
      if (token == null) {
        _wanted = false;                                           // chưa đăng nhập: không thử lại
        _events.add(const ChatAuthFailed());
        connection.value = ConnectionStatus.offline;
        return;
      }
      final channel = _connect(_uri, token);                       // (1)
      try {
        await channel.ready;
      } catch (_) {
        _scheduleReconnect();                                      // (5) không mở được
        return;
      }
      if (!_wanted) {                                              // stop() được gọi trong lúc chờ
        await channel.sink.close(ws_status.normalClosure);
        return;
      }
      _channel = channel;
      _attempt = 0;
      connection.value = ConnectionStatus.connected;
      _subscription = channel.stream.listen(
        _onData,                                                   // (4)
        onError: (Object _) {},                                    // lỗi luôn đi kèm done: xử lý ở onDone
        onDone: () => _onClosed(channel.closeCode),
      );
      _events.add(const ChatConnected());                          // (2)
    } finally {
      _opening = false;
    }
  }

  void _onData(Object? raw) {
    if (raw is! String) return;
    final Object? json;
    try {
      json = jsonDecode(raw);
    } on FormatException {
      return; // message hỏng: bỏ qua, không làm sập kết nối
    }
    if (json case {'type': 'message'}) {
      final message = ChatMessage.tryParse(json);
      if (message != null) _events.add(ChatMessageReceived(message));
    }
  }

  void _onClosed(int? code) {
    _channel = null;
    _subscription = null;
    if (!_wanted) return;
    if (code == ws_status.policyViolation || code == 4401) {       // (7) không thử lại mù quáng
      _wanted = false;
      connection.value = ConnectionStatus.offline;
      _events.add(const ChatAuthFailed());
      return;
    }
    _scheduleReconnect();                                          // (5)
  }

  void _scheduleReconnect() {
    if (!_wanted) return;
    connection.value = ConnectionStatus.reconnecting;
    final delay = backoffDelay(_attempt++, random: _random);
    _retryTimer = Timer(delay, () => unawaited(_open()));          // (6)
  }

  void send({required String clientId, required String text}) {
    final channel = _channel;
    if (channel == null) throw StateError('Chưa kết nối');
    channel.sink.add(jsonEncode({'type': 'send', 'clientId': clientId, 'text': text}));
  }

  Future<void> stop() async {                                      // (8)
    _wanted = false;
    _retryTimer?.cancel();
    _retryTimer = null;
    final channel = _channel;
    _channel = null;
    await _subscription?.cancel();                                 // cancel không gọi onDone
    _subscription = null;
    await channel?.sink.close(ws_status.normalClosure);           // không dùng goingAway: bị từ chối
    connection.value = ConnectionStatus.offline;
  }

  Future<void> dispose() async {
    await stop();
    await _events.close();
    connection.dispose();
  }
}
```

```dart
// lib/ui/chat/view_models/chat_view_model.dart
import 'dart:async';
import 'dart:collection';

import 'package:flutter/foundation.dart';

import '../../../data/repositories/chat_repository.dart';
import '../../../data/services/chat_socket_service.dart';
import '../../../domain/chat_models.dart';
import '../../../utils/result.dart';

class ChatViewModel extends ChangeNotifier {
  ChatViewModel({required this.roomId, required ChatSocketService socket, required ChatRepository repository})
      : _socket = socket,
        _repository = repository {
    _eventSubscription = _socket.events.listen(_onEvent);
    _socket.connection.addListener(notifyListeners);              // banner trạng thái kết nối
    unawaited(_socket.start());                                    // (1)
  }

  final String roomId;
  final ChatSocketService _socket;
  final ChatRepository _repository;
  late final StreamSubscription<ChatEvent> _eventSubscription;

  final _bySeq = SplayTreeMap<int, ChatMessage>();                 // sắp theo seq, khoá trùng thì ghi đè
  List<ChatMessage> get messages => List.unmodifiable(_bySeq.values);
  ConnectionStatus get connection => _socket.connection.value;
  bool authFailed = false;
  bool resyncFailed = false;

  int get _lastSeq => _bySeq.isEmpty ? 0 : _bySeq.lastKey()!;

  Future<void> _onEvent(ChatEvent event) async {
    switch (event) {
      case ChatConnected():
        await _resync();                                           // (3)(6)
      case ChatMessageReceived(:final message):
        _bySeq[message.seq] = message;                             // (4)
        notifyListeners();
      case ChatAuthFailed():
        authFailed = true;                                         // (7) tầng auth (5.1.3) xử lý tiếp
        notifyListeners();
    }
  }

  Future<void> _resync() async {
    final result = await _repository.messagesSince(roomId, afterSeq: _lastSeq);
    if (_disposed) return;                                         // màn đã đóng trong lúc chờ API
    switch (result) {
      case Ok(:final value):
        for (final message in value) {
          _bySeq[message.seq] = message;
        }
        resyncFailed = false;
      case Error():
        resyncFailed = true;                                       // giữ tin đang có, hiện cảnh báo
    }
    notifyListeners();
  }

  void pauseRealtime() => unawaited(_socket.stop());               // (8)
  void resumeRealtime() => unawaited(_socket.start());             // (8) → (1)

  bool _disposed = false;

  @override
  void dispose() {
    _disposed = true;
    _eventSubscription.cancel();
    _socket.connection.removeListener(notifyListeners);
    super.dispose();
  }
}
```

```dart
// lib/ui/chat/widgets/chat_screen.dart
import 'package:material_ui/material_ui.dart';

import '../../../domain/chat_models.dart';
import '../view_models/chat_view_model.dart';

class ChatScreen extends StatefulWidget {
  const ChatScreen({super.key, required this.viewModel});
  final ChatViewModel viewModel;

  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  late final AppLifecycleListener _lifecycle;

  @override
  void initState() {
    super.initState();
    _lifecycle = AppLifecycleListener(
      onPause: widget.viewModel.pauseRealtime,                     // (8)
      onResume: widget.viewModel.resumeRealtime,
    );
  }

  @override
  void dispose() {
    _lifecycle.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ListenableBuilder(
      listenable: widget.viewModel,
      builder: (context, _) {
        final vm = widget.viewModel;
        return Scaffold(
          appBar: AppBar(title: const Text('Phòng chat')),
          body: Column(
            children: [
              if (vm.connection == ConnectionStatus.reconnecting)
                const ListTile(leading: CircularProgressIndicator(), title: Text('Đang kết nối lại...')),
              if (vm.resyncFailed) const Text('Chưa tải được tin bị lỡ, sẽ thử lại khi kết nối lại.'),
              Expanded(
                child: ListView(
                  children: [
                    for (final m in vm.messages) ListTile(title: Text(m.text), subtitle: Text(m.sender)),
                  ],
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```

Ví dụ này tự viết dựa trên API của `web_socket_channel` (`IOWebSocketChannel.connect`, `ready`, `closeCode`, `status.dart`) và [`AppLifecycleListener`](https://api.flutter.dev/flutter/widgets/AppLifecycleListener-class.html); flutter/samples không có sample WebSocket. `Result`/`Ok`/`Error` theo `compass_app` [utils/result.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/result.dart). `ChatRepository.messagesSince` là một lời gọi REST như [5.1.1](http_rest_dio.md); ô nhập và nút gửi (dùng `Command1` như [4.1.1](../../session_04/state/changenotifier_valuenotifier.md)) được lược bớt.

**Kết quả và cách kiểm chứng:**

- Bật chế độ máy bay 20 giây rồi tắt: banner "Đang kết nối lại..." hiện; tắt máy bay, banner mất trong vài giây và tin được gửi trong lúc mất mạng xuất hiện đúng thứ tự (do resync).
- Cho server khởi động lại khi có nhiều client: log server cho thấy các lần nối lại rải ra trong vài giây chứ không dồn vào một thời điểm.
- Đưa app vào background: log server ghi close `1000`; mở lại: kết nối mới và một request resync.
- Unit test không cần server: truyền `ChannelFactory` trả về một `WebSocketChannel` giả (ví dụ dựng bằng `StreamChannelController` của package `stream_channel` rồi bọc lại) và `Random(0)` cố định để kiểm khoảng chờ (xem [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md)).

## So sánh với các cách tiếp cận khác

**Cách nhận dữ liệu realtime:**

| Cách | Chiều | Hạ tầng | Phù hợp | Không phù hợp |
|---|---|---|---|---|
| Polling định kỳ | Client hỏi | HTTP thường | Dữ liệu đổi chậm (vài phút), số client ít | Chat, vị trí, độ trễ dưới vài giây |
| Long polling | Client hỏi, server giữ request tới khi có dữ liệu | HTTP thường | Môi trường chặn WebSocket | Tần suất sự kiện cao |
| SSE (Server-Sent Events, `text/event-stream`) | Chỉ server → client | HTTP thường, một response kéo dài | Thông báo, feed, tiến độ, token stream của LLM | Client cũng phải gửi nhiều; trên mobile không có `EventSource` sẵn, phải tự đọc stream (`http` streamed response) |
| WebSocket | Hai chiều | Server và proxy phải hỗ trợ Upgrade | Chat, cộng tác, game, điều khiển thời gian thực | Dữ liệu đổi hiếm; chỉ cần một chiều |
| Push notification (FCM/APNs) | Server → thiết bị qua hệ điều hành | Dịch vụ của nền tảng | App đóng hoặc ở background | Luồng dữ liệu dày khi app đang mở |

SSE đáng chú ý vì được đánh giá thấp: [spec HTML](https://html.spec.whatwg.org/multipage/server-sent-events.html) quy định sẵn tự nối lại (`retry:`) và gửi bù theo `Last-Event-ID`, đúng hai việc phần 5–6 phải tự làm với WebSocket. Nếu dữ liệu chỉ đi từ server xuống và gửi lên đã có REST, SSE thường đơn giản hơn.

**REST và GraphQL:**

| Tiêu chí | REST | GraphQL |
|---|---|---|
| Hình dạng response | Server định theo endpoint | Client chọn field theo operation |
| Số round trip cho màn hình nhiều quan hệ | Thường nhiều | Một |
| HTTP caching, CDN | Tự nhiên (`GET` + URL) | Khó (thường `POST`); cache nằm ở client (normalized) |
| Mã lỗi | HTTP status | `errors` trong body, partial data |
| Hợp đồng | OpenAPI (tuỳ chọn) | Schema bắt buộc, introspection |
| Codegen | Từ OpenAPI (tuỳ chọn) | Từ schema + operation, phổ biến |
| Upload file, tải file lớn | Đơn giản | Cần spec multipart riêng, thường để lại cho REST |
| Chi phí phía server | Dự đoán được theo endpoint | Phải giới hạn độ sâu, độ phức tạp query |

**Đối chiếu với Android:**

| Flutter | Android | Khác biệt đáng nhớ |
|---|---|---|
| `web_socket_channel` (`IOWebSocketChannel`) | OkHttp `client.newWebSocket(request, listener)` (xem [OkHttp](../../../../knowledge/android/docs/session_08/networks/okhttp.md)) | OkHttp dùng callback `WebSocketListener` (`onOpen`, `onMessage`, `onClosing`, `onClosed`, `onFailure`); Dart dùng `Stream` + `ready`. Cả hai có `pingInterval` ở tầng giao thức; cả hai **không** tự reconnect |
| `graphql` + `graphql_codegen` | Apollo Kotlin (xem [Ktor and Apollo Android](../../../../knowledge/android/docs/session_08/networks/ktor_apollo.md)) | Apollo codegen bằng plugin Gradle, model sinh lúc build như `build_runner`; Apollo trả `ApolloResponse` với `data`/`errors`/`exception` tương tự `QueryResult` |
| `GraphQLCache` khoá mặc định `__typename:id` | Apollo normalized cache | Apollo mặc định khoá theo **đường dẫn** trong response, phải khai báo `@typePolicy(keyFields: "id")` hoặc `CacheKeyGenerator` để gộp theo id; từ Apollo Kotlin 5 cache là artifact riêng |
| `ObservableQuery.stream` | `apolloClient.query(...).watch()` trả `Flow` | Cùng ý tưởng: phát lại khi bản ghi cache đổi |
| `WebSocketLink` + `graphqlTransportWs` | `WebSocketNetworkTransport` với `GraphQLWsProtocol` | Apollo Kotlin hỗ trợ cả `graphql-transport-ws` lẫn giao thức cũ, cũng phải chọn đúng |

## Khi nào nên và không nên dùng

**Nên dùng WebSocket khi:**

- Server cần đẩy dữ liệu xuống với độ trễ dưới một giây, và client cũng gửi lên thường xuyên trên cùng phiên (chat, soạn thảo cộng tác, game, điều khiển thiết bị).
- Tần suất message cao và message nhỏ: chi phí header gần như bằng không sau handshake.

**Không nên dùng WebSocket khi:**

- Dữ liệu chỉ cần lúc mở màn hình, hoặc đổi vài phút một lần: REST với pull-to-refresh hay polling thưa đơn giản và rẻ hơn nhiều.
- Chỉ server → client: cân nhắc SSE trước.
- App cần nhận khi đang đóng: đó là việc của push notification; WebSocket chỉ bổ sung khi app ở foreground.
- Hạ tầng (load balancer, proxy) không hỗ trợ kết nối dài, hoặc chưa tính tới chi phí giữ hàng nghìn kết nối đồng thời.

**Nên dùng GraphQL khi:**

- Backend đã cung cấp GraphQL (GitHub, Hasura, nhiều CMS headless), hoặc nhiều client cần hình dạng dữ liệu khác nhau từ cùng một nguồn.
- Màn hình đi qua nhiều quan hệ và object được chia sẻ giữa nhiều màn: normalized cache giải đúng bài "sửa một chỗ, mọi chỗ cập nhật".
- Muốn hợp đồng có kiểu chặt giữa client và server, sinh code thay vì viết model tay.

**Không nên dùng GraphQL khi:**

- API nhỏ, ổn định, ít quan hệ: một vài endpoint REST với `json_serializable` đủ và dễ debug hơn.
- Nặng về file (upload ảnh, tải video): giữ REST cho phần đó, kể cả khi phần còn lại là GraphQL.
- Cần HTTP cache/CDN công khai cho dữ liệu đọc nhiều mà không có persisted query.
- Backend không giới hạn được độ phức tạp query: một query lồng sâu có thể làm quá tải server.

## Sai lầm thường gặp

**1. Listen `channel.stream` hai lần.**

```dart
// SAI: hai StreamBuilder trên cùng một single-subscription stream.
StreamBuilder(stream: channel.stream, builder: _buildLastMessage),
StreamBuilder(stream: channel.stream, builder: _buildUnreadBadge), // Bad state: Stream has already been listened to
```

Lỗi lộ ra khi màn hình build. Sửa: một nơi (service) listen channel và phát lại qua `StreamController.broadcast()`, hoặc dùng `channel.stream.asBroadcastStream()` một lần và giữ lại kết quả (không gọi trong `build`).

**2. Gửi trước khi `ready` và không bắt lỗi kết nối.**

```dart
final channel = WebSocketChannel.connect(uri);
channel.sink.add(jsonEncode(hello)); // SAI: handshake còn chưa xong; mất mạng thì lỗi bị nuốt
```

Lỗi lộ ra là "thỉnh thoảng message đầu tiên không tới" và không có log. Sửa: `await channel.ready` trong `try`, xử lý `WebSocketChannelException` (bọc `SocketException`) và `TimeoutException`, và đặt `connectTimeout` với `IOWebSocketChannel`.

**3. Không có heartbeat.** App vẫn báo `connected` sau khi đổi mạng nhưng không nhận thêm tin nào. Sửa: `pingInterval` trên `IOWebSocketChannel`, hoặc ping/pong tầng ứng dụng kèm `stream.timeout(...)` trên web (phần 4).

**4. Reconnect ngay hoặc theo khoảng cố định.**

```dart
onDone: () => _connect(), // SAI: server đang khởi động lại thì đây là vòng lặp vô hạn, dồn dập
```

Lộ ra khi server deploy: tải tăng vọt lúc server vừa lên. Sửa: `backoffDelay` với full jitter, dừng hẳn với close code auth/policy (phần 5).

**5. Reconnect mà không resync.** Banner biến mất nhưng tin gửi trong lúc mất mạng không bao giờ hiện. Sửa: resync theo mốc `seq` mỗi lần `connected` (phần 6).

**6. Quên `id` (hoặc `__typename`) trong selection.**

```graphql
mutation AddStar($starrableId: ID!) {
  addStar(input: { starrableId: $starrableId }) {
    starrable { viewerHasStarred }   # SAI: không có id, cache không biết object nào cần cập nhật
  }
}
```

Mutation thành công nhưng danh sách vẫn hiện trạng thái cũ, và `refetch()` bị rải khắp nơi để chữa. Sửa: luôn chọn `id` cho object có định danh; để `addTypename: true` của `graphql_codegen` hoặc tự thêm `__typename`.

**7. Coi HTTP 200 là thành công, hoặc để `ErrorPolicy.none` rồi thắc mắc vì sao mất dữ liệu.** Một field con lỗi làm cả màn hình báo lỗi dù 95% dữ liệu có sẵn. Sửa: kiểm tra `result.hasException`, phân biệt `linkException` và `graphqlErrors`, chọn `ErrorPolicy.all` cho màn hình chịu được partial data, rẽ nhánh theo `extensions.code`.

**8. Dùng subprotocol mặc định của `WebSocketLink` với server hiện đại.** Query/mutation qua HTTP chạy bình thường, chỉ subscription im lặng hoặc socket đóng ngay sau handshake. Sửa: `subProtocol: GraphQLProtocol.graphqlTransportWs`, và kiểm tra server dùng thư viện nào.

**9. `watchQuery` không phát gì.** `WatchQueryOptions` (và `WatchOptions$...` sinh ra) có `fetchResults` mặc định `false`: `ObservableQuery` được tạo, `stream` được listen, nhưng không có request nào. Sửa: `fetchResults: true` hoặc gọi `observableQuery.fetchResults()`. Và nhớ `close()` `ObservableQuery` khi repository/ViewModel bị huỷ, không thì nó tiếp tục nghe cache.

**10. Giữ socket mở trong background, hoặc đóng bằng `goingAway`.** Kết nối bị cắt không báo khi app bị treo. Sửa: đóng ở `onPause` với `1000` (`sink.close(1001)` ném `ArgumentError` và không đóng được), mở lại và resync ở `onResume`.

## Lịch sử phát triển

- **2011 (12)**: [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455) chuẩn hoá WebSocket (IETF nhóm HyBi), sau nhiều bản nháp không tương thích nhau thời HTML5.
- **2012–2015**: Facebook dùng GraphQL nội bộ cho app mobile từ 2012, công bố bản spec nháp đầu tiên vào **7/2015** (bản "July 2015" trên spec.graphql.org) cùng bản cài đặt tham chiếu `graphql-js`.
- **2016**: `web_socket_channel` 1.0.0 (3/2016) đưa WebSocket đa nền tảng vào Dart bằng mô hình `StreamChannel`. Apollo phát hành `subscriptions-transport-ws` (8/2016) với subprotocol `graphql-ws`.
- **2018**: [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441) cho WebSocket chạy trên HTTP/2. GraphQL chuyển sang GraphQL Foundation thuộc Linux Foundation (11/2018). Spec bản June 2018 đưa subscription vào spec. Package `graphql` cho Dart ra bản 0.0.1 (5/2018).
- **2021**: `graphql` 4.0 (1/2021) chuyển sang hệ link `gql` dùng chung với `ferry`, tách cache khỏi persistence (`store`), thêm kiểm tra cấu trúc dữ liệu khi ghi cache; 5.0 (6/2021). `web_socket_channel` 2.0.0 (2/2021) hỗ trợ null safety. `graphql_codegen` 0.1.0 (5/2021). Spec bản October 2021.
- **2021–2022**: `subscriptions-transport-ws` ra bản cuối 0.11.0 (11/2021); README của repo ghi thư viện gần như không được bảo trì từ sau 2018, npm đánh dấu deprecated và khuyên chuyển sang `graphql-ws` (giao thức `graphql-transport-ws`). [RFC 9220](https://www.rfc-editor.org/rfc/rfc9220) (2022) cho WebSocket trên HTTP/3.
- **2023**: Flutter 3.13 thêm `AppLifecycleListener`. `web_socket_channel` 2.4.1 (12/2023) chuyển sang `package:web` (hỗ trợ WebAssembly) và yêu cầu `await ready` trong tài liệu.
- **2024**: `web_socket_channel` 3.0.0 (5/2024): `WebSocketChannel` thành `abstract interface`, `connect` dùng adapter trên package mới `web_socket` (3/2024), interface chung có conformance test cho `dart:io`, trình duyệt, `cupertino_http`, `ok_http`. `graphql_codegen` 1.0.0 (8/2024).
- **2025**: `graphql` 5.2.0 (4/2025), ba năm sau 5.1.0 và một chuỗi bản beta. `graphql_codegen` 2.0 (8/2025) và 3.0 (10/2025) theo `build` 3 và 4. Spec bản September 2025.
- **2026**: `graphql` 5.2.4 / `graphql_flutter` 5.3.0 (3/2026), `graphql_codegen` 3.0.2 (7/2026). Spec bản [September 2026](https://spec.graphql.org/September2026/), bản hiện hành.

## Kết nối hệ thống

**Tiên quyết:**

- [1.3.2 Streams](../../session_01/async/streams.md): `stream`/`sink` của channel, single-subscription và broadcast, `StreamSubscription.cancel`.
- [1.3.1 Futures and async/await](../../session_01/async/futures_async_await.md): `ready`, timeout, xử lý lỗi bất đồng bộ.
- [5.1.1 REST APIs with http and Dio](http_rest_dio.md): request HTTP, interceptor (cùng ý tưởng với link chain), cấu hình cleartext/ATS, REST dùng cho resync.
- [5.1.2 JSON Serialization and Codegen](json_serialization_codegen.md): parse JSON, `build_runner`.

**Liên quan:**

- [Tổng quan Session 05](../index.md): chọn REST, WebSocket hay GraphQL trong bức tranh chung từ server tới UI.
- [5.1.3 Authentication and Token Handling](authentication_tokens.md): token cho handshake WebSocket, `connection_init`, `AuthLink`, xử lý `4401`/`4403`.
- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): ViewModel, `Command`, `ListenableBuilder`.
- [4.2.5 RxDart and Reactive Streams](../../session_04/state/rxdart_reactive_streams.md): `BehaviorSubject` cho trạng thái kết nối; `graphql` dùng `rxdart` bên trong.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): sealed class cho sự kiện socket.
- Android: [OkHttp](../../../../knowledge/android/docs/session_08/networks/okhttp.md) (WebSocket, `pingInterval`), [Ktor and Apollo Android](../../../../knowledge/android/docs/session_08/networks/ktor_apollo.md) (Apollo Kotlin, normalized cache).

**Học tiếp:**

- [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md): lưu message và cache GraphQL xuống đĩa để mở app offline.
- [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md): push notification khi app không mở.
- [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md), [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md): vị trí và vòng đời của service giữ kết nối dài.
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md): test service bằng channel giả, test `updateQuery` và mapping `QueryResult`.

## Developer Curiosity Checklist

- Một kết nối mất sóng trong thang máy được phát hiện sau bao lâu nếu `pingInterval` là 25 giây, và nếu không đặt `pingInterval` thì sao?
- Close code `1006` có bao giờ được server gửi không? App nên reconnect khi gặp nó không?
- Một tin nhắn tới qua socket đúng lúc resync đang chạy: điều gì đảm bảo nó không hiện hai lần trong ví dụ chat?
- Mutation `AddStar` không chọn `id` thì cache lưu `starrable` ở đâu, và vì sao danh sách không đổi?
- Vì sao `WebSocketLink` vẫn cần resync dù nó tự gửi lại `subscribe` sau khi nối lại?
- Trên Flutter web, gắn token cho WebSocket bằng cách nào, và cách nào trong số đó có rủi ro lộ token?

## Tham khảo

- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455) (handshake mục 1.3 và 4, frame mục 5.2, ping/pong mục 5.5, close code mục 7.4); [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441), [RFC 9220](https://www.rfc-editor.org/rfc/rfc9220).
- Flutter cookbook: [Communicate with WebSockets](https://docs.flutter.dev/cookbook/networking/web-sockets) (Flutter 3.50, `material_ui`, `wss://echo.websocket.org`).
- [`web_socket_channel`](https://pub.dev/packages/web_socket_channel) 3.0.3, source trong [dart-lang/http/pkgs/web_socket_channel](https://github.com/dart-lang/http/tree/master/pkgs/web_socket_channel): `lib/src/channel.dart` (`connect`, `ready`, `WebSocketSink.close`), `lib/io.dart` (`headers`, `pingInterval`, `connectTimeout`), `lib/adapter_web_socket_channel.dart`, `lib/status.dart`, [example/example.dart](https://github.com/dart-lang/http/blob/master/pkgs/web_socket_channel/example/example.dart), CHANGELOG.
- [`web_socket`](https://pub.dev/packages/web_socket) 1.0.1: README (các cài đặt và conformance test).
- API Flutter: [AppLifecycleListener](https://api.flutter.dev/flutter/widgets/AppLifecycleListener-class.html).
- Marc Brooker, [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/), AWS Architecture Blog.
- [HTML Living Standard: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- [GraphQL Specification, September 2026](https://spec.graphql.org/September2026/): [Errors](https://spec.graphql.org/September2026/#sec-Errors), [Response Format](https://spec.graphql.org/September2026/#sec-Response-Format), [Single Root Field](https://spec.graphql.org/September2026/#sec-Single-Root-Field); danh sách các bản ở [spec.graphql.org](https://spec.graphql.org/).
- graphql.org: [Pagination](https://graphql.org/learn/pagination/), [Serving over HTTP](https://graphql.org/learn/serving-over-http/).
- [GraphQL over WebSocket Protocol (`graphql-transport-ws`)](https://github.com/enisdenjo/graphql-ws/blob/master/PROTOCOL.md).
- [`graphql`](https://pub.dev/packages/graphql) 5.2.4, repo [zino-hofmann/graphql-flutter](https://github.com/zino-hofmann/graphql-flutter): [README](https://github.com/zino-hofmann/graphql-flutter/blob/main/packages/graphql/README.md) (Basic Usage, Subscriptions, Normalization, Policies, Exceptions, Links, Code generation), [example/lib/main.dart](https://github.com/zino-hofmann/graphql-flutter/blob/main/packages/graphql/example/lib/main.dart), source `lib/src/links/websocket_link/websocket_link.dart` và `websocket_client.dart` (subprotocol mặc định, `onConnectionLost`, ping), `lib/src/core/policies.dart` (policy mặc định), `lib/src/core/query_options.dart` (`fetchResults`, `FetchMoreOptions`, `UpdateQuery`), `lib/src/core/fetch_more.dart`.
- [`graphql_codegen`](https://pub.dev/packages/graphql_codegen) 3.0.2, repo [heftapp/graphql_codegen](https://github.com/heftapp/graphql_codegen): README (Basic Usage, Options, Clients, Add typename), fixture `test/assets/graphql_client/document.graphql.dart` (tên class và extension sinh ra).
- [`ferry`](https://pub.dev/packages/ferry), [`ferry_generator`](https://pub.dev/packages/ferry_generator), [`artemis`](https://pub.dev/packages/artemis), [`normalize`](https://pub.dev/packages/normalize) (định dạng bản ghi `$ref`): trang pub.dev, đối chiếu version, ngày phát hành, publisher (11/2026).
- GitHub GraphQL API: [Public schema](https://docs.github.com/en/graphql/overview/public-schema), [Using pagination in the GraphQL API](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api), [Rate limits and query limits](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api).
- [Countries GraphQL API](https://countries.trevorblades.com/graphql): API công khai không cần token để thử.
- [flutter/samples](https://github.com/flutter/samples) `compass_app`: [utils/result.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/result.dart), [utils/command.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/command.dart); [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide).
- Apollo Kotlin: [Normalized cache](https://www.apollographql.com/docs/kotlin/caching/normalized-cache).
