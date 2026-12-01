# مكتبة httpx للغة APL

عميل HTTP. كلمات عربية للغة APL تلف حزمة Python الحقيقية `httpx`.

## التثبيت

```
عمار مكتبة تحميل httpx
```

أو من داخل مشروعك:

```apl
استورد httpx
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `httpx`، فلازم تكون متسطبة:

```
pip install httpx
```

## الكلمات اللي بتضيفها

**224 عنصراً عربياً** (الدوال: 162، الثوابت: 62).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `اتش_تي_تي_بي_اكس_ASGI_ترانسبورت` | `httpx.ASGITransport` | دالة |
| `اتش_تي_تي_بي_اكس_ASGI_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx.ASGITransport.handle_async_request` | دالة |
| `اتش_تي_تي_بي_اكس_HTTP_ترانسبورت` | `httpx.HTTPTransport` | دالة |
| `اتش_تي_تي_بي_اكس_HTTP_ترانسبورت_أغلق` | `httpx.HTTPTransport.close` | دالة |
| `اتش_تي_تي_بي_اكس_HTTP_ترانسبورت_هاندل_ريكويست` | `httpx.HTTPTransport.handle_request` | دالة |
| `اتش_تي_تي_بي_اكس_HTTP_خطأ` | `httpx.HTTPError` | دالة |
| `اتش_تي_تي_بي_اكس_HTTP_ستاتوس_خطأ` | `httpx.HTTPStatusError` | دالة |
| `اتش_تي_تي_بي_اكس_URL` | `httpx.URL` | دالة |
| `اتش_تي_تي_بي_اكس_URL_اربط` | `httpx.URL.join` | دالة |
| `اتش_تي_تي_بي_اكس_URL_انسخ_أضف_بارام` | `httpx.URL.copy_add_param` | دالة |
| `اتش_تي_تي_بي_اكس_URL_انسخ_احذف_بارام` | `httpx.URL.copy_remove_param` | دالة |
| `اتش_تي_تي_بي_اكس_URL_انسخ_ضبط_بارام` | `httpx.URL.copy_set_param` | دالة |
| `اتش_تي_تي_بي_اكس_URL_انسخ_ميرج_بارامس` | `httpx.URL.copy_merge_params` | دالة |
| `اتش_تي_تي_بي_اكس_URL_انسخ_ويث` | `httpx.URL.copy_with` | دالة |
| `اتش_تي_تي_بي_اكس_WSGI_ترانسبورت` | `httpx.WSGITransport` | دالة |
| `اتش_تي_تي_بي_اكس_WSGI_ترانسبورت_هاندل_ريكويست` | `httpx.WSGITransport.handle_request` | دالة |
| `اتش_تي_تي_بي_اكس_أساس_ترانسبورت` | `httpx.BaseTransport` | دالة |
| `اتش_تي_تي_بي_اكس_أساس_ترانسبورت_أغلق` | `httpx.BaseTransport.close` | دالة |
| `اتش_تي_تي_بي_اكس_أساس_ترانسبورت_هاندل_ريكويست` | `httpx.BaseTransport.handle_request` | دالة |
| `اتش_تي_تي_بي_اكس_أغلق_خطأ` | `httpx.CloseError` | دالة |
| `اتش_تي_تي_بي_اكس_إنشاء_سل_كونتيكست` | `httpx.create_ssl_context` | دالة |
| `اتش_تي_تي_بي_اكس_احذف` | `httpx.delete` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_HTTP_ترانسبورت` | `httpx.AsyncHTTPTransport` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_HTTP_ترانسبورت_اكلوس` | `httpx.AsyncHTTPTransport.aclose` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_HTTP_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx.AsyncHTTPTransport.handle_async_request` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_أساس_ترانسبورت` | `httpx.AsyncBaseTransport` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_أساس_ترانسبورت_اكلوس` | `httpx.AsyncBaseTransport.aclose` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_أساس_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx.AsyncBaseTransport.handle_async_request` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_بيت_تدفق` | `httpx.AsyncByteStream` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_بيت_تدفق_اكلوس` | `httpx.AsyncByteStream.aclose` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت` | `httpx.AsyncClient` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_احذف` | `httpx.AsyncClient.delete` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_اكلوس` | `httpx.AsyncClient.aclose` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_باتش` | `httpx.AsyncClient.patch` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_بوت` | `httpx.AsyncClient.put` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_بوست` | `httpx.AsyncClient.post` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_تدفق` | `httpx.AsyncClient.stream` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_جلب` | `httpx.AsyncClient.get` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_خيارات` | `httpx.AsyncClient.options` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_رأس` | `httpx.AsyncClient.head` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_ريكويست` | `httpx.AsyncClient.request` | دالة |
| `اتش_تي_تي_بي_اكس_اسينك_كلينت_سيند` | `httpx.AsyncClient.send` | دالة |
| `اتش_تي_تي_بي_اكس_اقرأ_خطأ` | `httpx.ReadError` | دالة |
| `اتش_تي_تي_بي_اكس_اقرأ_مهلة` | `httpx.ReadTimeout` | دالة |
| `اتش_تي_تي_بي_اكس_اكتب_خطأ` | `httpx.WriteError` | دالة |
| `اتش_تي_تي_بي_اكس_اكتب_مهلة` | `httpx.WriteTimeout` | دالة |
| `اتش_تي_تي_بي_اكس_اوث` | `httpx.Auth` | دالة |
| `اتش_تي_تي_بي_اكس_اوث_اسينك_اوث_فلو` | `httpx.Auth.async_auth_flow` | دالة |
| `اتش_تي_تي_بي_اكس_اوث_اوث_فلو` | `httpx.Auth.auth_flow` | دالة |
| `اتش_تي_تي_بي_اكس_اوث_تزامن_اوث_فلو` | `httpx.Auth.sync_auth_flow` | دالة |
| `اتش_تي_تي_بي_اكس_باتش` | `httpx.patch` | دالة |
| `اتش_تي_تي_بي_اكس_باسيك_اوث` | `httpx.BasicAuth` | دالة |
| `اتش_تي_تي_بي_اكس_باسيك_اوث_اوث_فلو` | `httpx.BasicAuth.auth_flow` | دالة |
| `اتش_تي_تي_بي_اكس_بروتوكول_خطأ` | `httpx.ProtocolError` | دالة |
| `اتش_تي_تي_بي_اكس_بروكسي` | `httpx.Proxy` | دالة |
| `اتش_تي_تي_بي_اكس_بروكسي_خطأ` | `httpx.ProxyError` | دالة |
| `اتش_تي_تي_بي_اكس_بوت` | `httpx.put` | دالة |
| `اتش_تي_تي_بي_اكس_بوست` | `httpx.post` | دالة |
| `اتش_تي_تي_بي_اكس_بول_مهلة` | `httpx.PoolTimeout` | دالة |
| `اتش_تي_تي_بي_اكس_بيت_تدفق` | `httpx.ByteStream` | دالة |
| `اتش_تي_تي_بي_اكس_تدفق` | `httpx.stream` | دالة |
| `اتش_تي_تي_بي_اكس_تدفق_خطأ` | `httpx.StreamError` | دالة |
| `اتش_تي_تي_بي_اكس_تدفق_كلوسيد` | `httpx.StreamClosed` | دالة |
| `اتش_تي_تي_بي_اكس_تدفق_كونسوميد` | `httpx.StreamConsumed` | دالة |
| `اتش_تي_تي_بي_اكس_ترانسبورت_خطأ` | `httpx.TransportError` | دالة |
| `اتش_تي_تي_بي_اكس_تزامن_بيت_تدفق` | `httpx.SyncByteStream` | دالة |
| `اتش_تي_تي_بي_اكس_تزامن_بيت_تدفق_أغلق` | `httpx.SyncByteStream.close` | دالة |
| `اتش_تي_تي_بي_اكس_تو_كثير_ريديريكتس` | `httpx.TooManyRedirects` | دالة |
| `اتش_تي_تي_بي_اكس_جلب` | `httpx.get` | دالة |
| `اتش_تي_تي_بي_اكس_خيارات` | `httpx.options` | دالة |
| `اتش_تي_تي_بي_اكس_ديجيست_اوث` | `httpx.DigestAuth` | دالة |
| `اتش_تي_تي_بي_اكس_ديجيست_اوث_اوث_فلو` | `httpx.DigestAuth.auth_flow` | دالة |
| `اتش_تي_تي_بي_اكس_ديكودينج_خطأ` | `httpx.DecodingError` | دالة |
| `اتش_تي_تي_بي_اكس_رأس` | `httpx.head` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس` | `httpx.Response` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_أغلق` | `httpx.Response.close` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_اريد` | `httpx.Response.aread` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_اقرأ` | `httpx.Response.read` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_اكلوس` | `httpx.Response.aclose` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_تكرار_أسطر` | `httpx.Response.iter_lines` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_تكرار_بايتات` | `httpx.Response.iter_bytes` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_تكرار_راو` | `httpx.Response.iter_raw` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_تكرار_نص` | `httpx.Response.iter_text` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_جسون` | `httpx.Response.json` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_ريس_فور_ستاتوس` | `httpx.Response.raise_for_status` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_نوت_اقرأ` | `httpx.ResponseNotRead` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_يتير_أسطر` | `httpx.Response.aiter_lines` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_يتير_بايتات` | `httpx.Response.aiter_bytes` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_يتير_راو` | `httpx.Response.aiter_raw` | دالة |
| `اتش_تي_تي_بي_اكس_ريسبونس_يتير_نص` | `httpx.Response.aiter_text` | دالة |
| `اتش_تي_تي_بي_اكس_ريكويست` | `httpx.Request` | دالة |
| `اتش_تي_تي_بي_اكس_ريكويست_2` | `httpx.request` | دالة |
| `اتش_تي_تي_بي_اكس_ريكويست_اريد` | `httpx.Request.aread` | دالة |
| `اتش_تي_تي_بي_اكس_ريكويست_اقرأ` | `httpx.Request.read` | دالة |
| `اتش_تي_تي_بي_اكس_ريكويست_خطأ` | `httpx.RequestError` | دالة |
| `اتش_تي_تي_بي_اكس_ريكويست_نوت_اقرأ` | `httpx.RequestNotRead` | دالة |
| `اتش_تي_تي_بي_اكس_ريموت_بروتوكول_خطأ` | `httpx.RemoteProtocolError` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت` | `httpx.Client` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_أغلق` | `httpx.Client.close` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_احذف` | `httpx.Client.delete` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_باتش` | `httpx.Client.patch` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_بوت` | `httpx.Client.put` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_بوست` | `httpx.Client.post` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_تدفق` | `httpx.Client.stream` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_جلب` | `httpx.Client.get` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_خيارات` | `httpx.Client.options` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_رأس` | `httpx.Client.head` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_ريكويست` | `httpx.Client.request` | دالة |
| `اتش_تي_تي_بي_اكس_كلينت_سيند` | `httpx.Client.send` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس` | `httpx.codes` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_جلب_ريسون_فراس` | `httpx.codes.get_reason_phrase` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_هل_خطأ` | `httpx.codes.is_error` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_هل_ريديريكت` | `httpx.codes.is_redirect` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_هل_سوكسيس` | `httpx.codes.is_success` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_هل_سيرفير_خطأ` | `httpx.codes.is_server_error` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_هل_كلينت_خطأ` | `httpx.codes.is_client_error` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_هل_ينفورماتيونال` | `httpx.codes.is_informational` | دالة |
| `اتش_تي_تي_بي_اكس_كوكي_كونفليكت` | `httpx.CookieConflict` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس` | `httpx.Cookies` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_احذف` | `httpx.Cookies.delete` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_امسح` | `httpx.Cookies.clear` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_جلب` | `httpx.Cookies.get` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_حدّث` | `httpx.Cookies.update` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_ضبط` | `httpx.Cookies.set` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_ضبط_كوكي_هيدير` | `httpx.Cookies.set_cookie_header` | دالة |
| `اتش_تي_تي_بي_اكس_كوكيس_يكستراكت_كوكيس` | `httpx.Cookies.extract_cookies` | دالة |
| `اتش_تي_تي_بي_اكس_كونيكت_خطأ` | `httpx.ConnectError` | دالة |
| `اتش_تي_تي_بي_اكس_كونيكت_مهلة` | `httpx.ConnectTimeout` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس` | `httpx.QueryParams` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_أضف` | `httpx.QueryParams.add` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_احذف` | `httpx.QueryParams.remove` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_جلب` | `httpx.QueryParams.get` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_جلب_قائمة` | `httpx.QueryParams.get_list` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_حدّث` | `httpx.QueryParams.update` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_ضبط` | `httpx.QueryParams.set` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_عناصر` | `httpx.QueryParams.items` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_قيم` | `httpx.QueryParams.values` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_مفاتيح` | `httpx.QueryParams.keys` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_مولتي_عناصر` | `httpx.QueryParams.multi_items` | دالة |
| `اتش_تي_تي_بي_اكس_كويري_بارامس_ميرج` | `httpx.QueryParams.merge` | دالة |
| `اتش_تي_تي_بي_اكس_لوكال_بروتوكول_خطأ` | `httpx.LocalProtocolError` | دالة |
| `اتش_تي_تي_بي_اكس_ليميتس` | `httpx.Limits` | دالة |
| `اتش_تي_تي_بي_اكس_مهلة` | `httpx.Timeout` | دالة |
| `اتش_تي_تي_بي_اكس_مهلة_اس_قاموس` | `httpx.Timeout.as_dict` | دالة |
| `اتش_تي_تي_بي_اكس_مهلة_استثناء` | `httpx.TimeoutException` | دالة |
| `اتش_تي_تي_بي_اكس_موك_ترانسبورت` | `httpx.MockTransport` | دالة |
| `اتش_تي_تي_بي_اكس_موك_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx.MockTransport.handle_async_request` | دالة |
| `اتش_تي_تي_بي_اكس_موك_ترانسبورت_هاندل_ريكويست` | `httpx.MockTransport.handle_request` | دالة |
| `اتش_تي_تي_بي_اكس_نيت_RC_اوث` | `httpx.NetRCAuth` | دالة |
| `اتش_تي_تي_بي_اكس_نيت_RC_اوث_اوث_فلو` | `httpx.NetRCAuth.auth_flow` | دالة |
| `اتش_تي_تي_بي_اكس_نيتورك_خطأ` | `httpx.NetworkError` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس` | `httpx.Headers` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_انسخ` | `httpx.Headers.copy` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_جلب` | `httpx.Headers.get` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_جلب_قائمة` | `httpx.Headers.get_list` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_حدّث` | `httpx.Headers.update` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_عناصر` | `httpx.Headers.items` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_قيم` | `httpx.Headers.values` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_مفاتيح` | `httpx.Headers.keys` | دالة |
| `اتش_تي_تي_بي_اكس_هيديرس_مولتي_عناصر` | `httpx.Headers.multi_items` | دالة |
| `اتش_تي_تي_بي_اكس_ونسوبورتيد_بروتوكول` | `httpx.UnsupportedProtocol` | دالة |
| `اتش_تي_تي_بي_اكس_ينفاليد_URL` | `httpx.InvalidURL` | دالة |
| `اتش_تي_تي_بي_اكس_كوديس_BAD_جاتيوي` | `httpx.codes.BAD_GATEWAY` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_BAD_ريكويست` | `httpx.codes.BAD_REQUEST` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_EARLY_HINTS` | `httpx.codes.EARLY_HINTS` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_FOUND` | `httpx.codes.FOUND` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_GONE` | `httpx.codes.GONE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_HTTP_فيرسيون_NOT_سوبورتيد` | `httpx.codes.HTTP_VERSION_NOT_SUPPORTED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_IM_A_تيبوت` | `httpx.codes.IM_A_TEAPOT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_IM_USED` | `httpx.codes.IM_USED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_LOOP_ديتيكتيد` | `httpx.codes.LOOP_DETECTED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_MOVED_بيرمانينتلي` | `httpx.codes.MOVED_PERMANENTLY` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_MULTI_ستاتوس` | `httpx.codes.MULTI_STATUS` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NON_اوثوريتاتيف_ينفورماتيون` | `httpx.codes.NON_AUTHORITATIVE_INFORMATION` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NOT_FOUND` | `httpx.codes.NOT_FOUND` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NOT_اكسيبتابل` | `httpx.codes.NOT_ACCEPTABLE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NOT_موديفيد` | `httpx.codes.NOT_MODIFIED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NOT_يكستينديد` | `httpx.codes.NOT_EXTENDED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NOT_يمبليمينتيد` | `httpx.codes.NOT_IMPLEMENTED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_NO_كونتينت` | `httpx.codes.NO_CONTENT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_OK` | `httpx.codes.OK` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_PROXY_اوثينتيكاتيون_ريكويريد` | `httpx.codes.PROXY_AUTHENTICATION_REQUIRED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_RESET_كونتينت` | `httpx.codes.RESET_CONTENT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_SEE_OTHER` | `httpx.codes.SEE_OTHER` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_TOO_EARLY` | `httpx.codes.TOO_EARLY` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_TOO_MANY_ريكويستس` | `httpx.codes.TOO_MANY_REQUESTS` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_USE_PROXY` | `httpx.codes.USE_PROXY` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_اكسيبتيد` | `httpx.codes.ACCEPTED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_الريدي_ريبورتيد` | `httpx.codes.ALREADY_REPORTED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_بارتيال_كونتينت` | `httpx.codes.PARTIAL_CONTENT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_بروسيسينج` | `httpx.codes.PROCESSING` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_بريكونديتيون_ريكويريد` | `httpx.codes.PRECONDITION_REQUIRED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_بريكونديتيون_فيليد` | `httpx.codes.PRECONDITION_FAILED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_بيرمانينت_ريديريكت` | `httpx.codes.PERMANENT_REDIRECT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_بيمينت_ريكويريد` | `httpx.codes.PAYMENT_REQUIRED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_تيمبوراري_ريديريكت` | `httpx.codes.TEMPORARY_REDIRECT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_جاتيوي_مهلة` | `httpx.codes.GATEWAY_TIMEOUT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ريكويست_URI_TOO_LONG` | `httpx.codes.REQUEST_URI_TOO_LONG` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ريكويست_مهلة` | `httpx.codes.REQUEST_TIMEOUT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ريكويست_هيدير_فيلدس_TOO_LARGE` | `httpx.codes.REQUEST_HEADER_FIELDS_TOO_LARGE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ريكويست_ينتيتي_TOO_LARGE` | `httpx.codes.REQUEST_ENTITY_TOO_LARGE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ريكويستيد_RANGE_NOT_ساتيسفيابل` | `httpx.codes.REQUESTED_RANGE_NOT_SATISFIABLE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_سويتشينج_بروتوكولس` | `httpx.codes.SWITCHING_PROTOCOLS` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_سيرفيك_ونافيلابل` | `httpx.codes.SERVICE_UNAVAILABLE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_طول_ريكويريد` | `httpx.codes.LENGTH_REQUIRED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_فاريانت_ALSO_نيجوتياتيس` | `httpx.codes.VARIANT_ALSO_NEGOTIATES` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_فوربيدين` | `httpx.codes.FORBIDDEN` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_فيليد_ديبيندينسي` | `httpx.codes.FAILED_DEPENDENCY` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_كريتيد` | `httpx.codes.CREATED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_كونتينوي` | `httpx.codes.CONTINUE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_كونفليكت` | `httpx.codes.CONFLICT` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_لوكيد` | `httpx.codes.LOCKED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_مولتيبل_تشويسيس` | `httpx.codes.MULTIPLE_CHOICES` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ميثود_NOT_الويد` | `httpx.codes.METHOD_NOT_ALLOWED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ميسديريكتيد_ريكويست` | `httpx.codes.MISDIRECTED_REQUEST` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_نيتورك_اوثينتيكاتيون_ريكويريد` | `httpx.codes.NETWORK_AUTHENTICATION_REQUIRED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_وبجراد_ريكويريد` | `httpx.codes.UPGRADE_REQUIRED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ونافيلابل_FOR_LEGAL_ريسونس` | `httpx.codes.UNAVAILABLE_FOR_LEGAL_REASONS` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_وناوثوريزيد` | `httpx.codes.UNAUTHORIZED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ونبروسيسابل_ينتيتي` | `httpx.codes.UNPROCESSABLE_ENTITY` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ونسوبورتيد_MEDIA_TYPE` | `httpx.codes.UNSUPPORTED_MEDIA_TYPE` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_يكسبيكتاتيون_فيليد` | `httpx.codes.EXPECTATION_FAILED` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ينتيرنال_سيرفير_ERROR` | `httpx.codes.INTERNAL_SERVER_ERROR` | ثابت |
| `اتش_تي_تي_بي_اكس_كوديس_ينسوفيسينت_ستوراج` | `httpx.codes.INSUFFICIENT_STORAGE` | ثابت |
