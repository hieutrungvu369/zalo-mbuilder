# Zalo Mini App — Tóm tắt nghiên cứu và hướng dẫn phát triển

> Nguồn: tài liệu chính thức Zalo Mini App (zmp-docs, mini.zalo.me), cập nhật đến 2024.

---

## 1. Zalo Mini App là gì?

**Zalo Mini App** là những "ứng dụng nhỏ" chạy trực tiếp trên nền tảng Zalo (Super App), được xây dựng trên nền tảng Web (HTML, CSS, JavaScript), tối ưu hóa để chạy trên Webview của ứng dụng Zalo và giao tiếp với Zalo qua **JavaScript Bridge (ZJSBridge)**.

### Đặc điểm chính
- **Không yêu cầu cài đặt**: người dùng truy cập ngay trong Zalo, không cần tải app riêng.
- **Kích thước nhỏ**: dưới 10MB.
- **Tận dụng tính năng sẵn có của Zalo**: đăng nhập Zalo, chia sẻ, follow OA, thanh toán, media picker, GPS, biometric auth, push notification, v.v.
- **Tín nhiệm cao**: ứng dụng được Zalo xác thực và kiểm duyệt trước khi phân phối.
- **Caching & cập nhật tự động**: tài nguyên lưu cache trong Zalo, bản cập nhật tải tự động khi người dùng truy cập.
- **Phân phối rộng**: tiếp cận hơn 70 triệu người dùng Zalo qua QR code, chat, feed, Mini Store.

---

## 2. Quy trình phát triển (5 bước)

### Bước 1: Tạo Mini App
1. **Đăng ký Zalo App** tại [Zalo for Developer](https://developers.zalo.me/). Một Zalo App có thể chứa nhiều Mini App. Kích hoạt ứng dụng trong Cài đặt → Kích hoạt ứng dụng.
2. **Tạo Mini App** tại [trang quản lý ứng dụng](https://mini.zalo.me/developers/): chọn Zalo App → "Tạo Mini App" → điền thông tin (tên, logo, ảnh bìa…).
   - Sau khi tạo, nhận được **Mini App ID**.

### Bước 2: Xác thực Mini App
Xác thực qua 2 cách:
- Xác thực bằng Zalo Official Account (OA).
- Xác thực bằng giấy tờ pháp lý.

### Bước 3: Xây dựng Mini App
- Liên hệ đối tác giải pháp của Zalo, hoặc
- **Tự xây dựng** (xem chi tiết ở phần 3).

### Bước 4: Phát hành Mini App
Nộp xét duyệt, tuân thủ Thỏa thuận & Điều khoản và Chính sách kiểm duyệt của Zalo Mini App. Sau khi duyệt, app được phân phối trên Mini Store và các kênh của Zalo.

### Bước 5: Gửi thông báo tới người dùng
Sử dụng nền tảng OA và ZNS (Zalo Notification Service) để gửi tin nhắn, thông báo tăng tương tác.

---

## 3. Hướng dẫn tự xây dựng Mini App (chi tiết)

### 3.1 Công cụ cần thiết
```bash
# Dev tool để khởi tạo và deploy
npm install -g zmp-cli

# SDK tương tác với API Zalo
npm install zmp-sdk
```

Khuyến nghị sử dụng **Vue 3** (Composition API) cùng **zmp-vue** và **zmp-core**.

### 3.2 Khởi tạo project
Nếu đã có Web App có sẵn, chuyển sang Mini App:
```bash
zmp init
```

Lệnh này tạo thêm 2 file tại root folder:
- `.env`: biến môi trường phục vụ deploy.
- `app-config.json`: cấu hình chung cho Mini App.

Ví dụ `app-config.json`:
```json
{
  "app": {
    "title": "My App",
    "headerColor": "#1843EF",
    "headerTitle": "My App Title",
    "textColor": "white",
    "leftButton": "back",
    "statusBar": "normal",
    "actionBarHidden": false
  },
  "debug": false,
  "listCSS": [],
  "listSyncJS": [],
  "listAsyncJS": []
}
```

Lưu ý: root element mặc định của project sau khi deploy phải có id là `"app"`.

### 3.3 Giao diện (Vue + ZaUI Components)
Sử dụng các component core của Zalo: `<zmp-app>`, `<zmp-page>`, `<zmp-view>`, `<zmp-box>`, `<zmp-navbar>`, `<zmp-list>`, `<zmp-button>`, v.v.

### 3.4 Quản lý state (Store)
Zalo cung cấp thư viện quản lý state centralized qua `zmp-core/lite`:

```js
import { createStore } from 'zmp-core/lite';

const store = createStore({
  state: {
    users: [],
    loading: false
  },
  actions: {
    getUsers({ state }, { total }) {
      state.loading = true;
      fetch('some-url')
        .then(res => res.json())
        .then(users => {
          state.users = users;      // gán giá trị mới để reactive
          state.loading = false;
        });
    }
  },
  getters: {
    users({ state }) { return state.users; },
    loading({ state }) { return state.loading; }
  }
});

export default store;
```

Sử dụng trong Vue component (bắt buộc Composition API / `<script setup>`):
```vue
<template>
  <zmp-page>
    <zmp-navbar back-link title="Store" />
    <zmp-list v-if="users.length">
      <zmp-list-item v-for="user in users" :title="user" :key="user" />
    </zmp-list>
    <zmp-card v-else inset>
      <zmp-button fill :loading="loading" @click="loadUsers">Load Users</zmp-button>
    </zmp-card>
  </zmp-page>
</template>

<script setup>
import { useStore } from 'zmp-vue';
import store from '../store';

const loading = useStore('loading');
const users = useStore('users');

const loadUsers = () => {
  store.dispatch('getUsers', { total: 10 });
};
</script>
```

### 3.5 Gắn API Zalo (zmp-sdk)
```js
import { authorize, getUserInfo } from 'zmp-sdk/apis';

await authorize();
const userInfo = await getUserInfo();
```

**Các nhóm API chính** (theo tài liệu v2.8.1):

| Nhóm | Ví dụ API |
|------|-----------|
| Events | `on`, `once`, `off`, `onConfirmToExit`, `onNetworkStatusChange` |
| User | `authorize`, `getUserID`, `getUserInfo`, `getAccessToken`, `getPhoneNumber`, `getSetting` |
| Basic | `getAppInfo`, `getSystemInfo`, `getDeviceIdAsync`, `getContextAsync` |
| Routing | `closeApp`, `openMiniApp`, `openWebview`, `getRouteParams`, `sendDataToPreviousMiniApp` |
| Data Caching | `setStorage`, `getStorage`, `removeStorage`, `clearStorage`, `getStorageInfo` |
| UI | `showToast`, `closeLoading`, `configAppView`, `setNavigationBarColor`, `hideKeyboard` |
| Location | `getLocation` |
| Media | `chooseImage`, `openMediaPicker`, `saveImageToGallery`, `requestCameraPermission` |
| Device | `getNetworkType`, `openPhone`, `openSMS`, `keepScreen`, `vibrate`, biometric auth |
| Zalo | `openProfile`, `openChat`, `followOA`, `unfollowOA`, `openShareSheet`, `openPostFeed`, `createShortcut`, `addRating` |
| Permission | `requestSendNotification`, `openPermissionSetting` |

> Lưu ý: Một số API yêu cầu gửi xét duyệt trước khi sử dụng thực tế. Tài khoản Admin của ứng dụng có thể dùng toàn bộ API trong quá trình phát triển mà không cần chờ duyệt.

### 3.6 Cấu hình module bundler
- **Vite**: set `base="./"` trong `vite.config.js`.
- **Webpack**: thiết lập `__webpack_public_path__ = `./${window.APP_VERSION}/";` để tải đúng static assets theo phiên bản.

### 3.7 Chạy thử nghiệm và Deploy
- Chạy thử nghiệm qua [Zalo Mini App Extension cho VSCode](https://mini.zalo.me/devtools/) hoặc `zmp-cli`.
- Scan QR code từ công cụ dev để trải nghiệm trên thiết bị thực.
- Sau khi hoàn thiện, deploy và gửi xét duyệt phát hành.

---

## 4. Ví dụ quy trình phát triển tóm tắt

```
1. Đăng ký Zalo App tại developers.zalo.me
2. Tạo Mini App tại mini.zalo.me/developers → nhận Mini App ID
3. Xác thực Mini App (OA hoặc giấy tờ)
4. Cài zmp-cli, zmp-sdk → zmp init trong project
5. Xây dựng giao diện với Vue + ZaUI Components
6. Quản lý state với zmp-core createStore
7. Gắn API Zalo qua zmp-sdk (authorize, getUserInfo, …)
8. Chạy thử nghiệm, debug qua VSCode Extension / zmp-cli
9. Deploy, gửi xét duyệt phát hành
10. Phân phối qua Mini Store, chia sẻ trong Zalo
```

---

## 5. Tài liệu tham khảo chính thức

- [Zalo Mini App Docs (API, Getting Started, DevTools)](https://stc-zmp.zadn.vn/zmp-docs/v2.8.1/api/)
- [Zalo Mini App Documents (Vue getting started, Store, Router)](https://mini.zalo.me/documents/vue/getting-started/store/)
- [Trang quản lý ứng dụng Mini App](https://mini.zalo.me/developers/)
- [Zalo for Developer](https://developers.zalo.me/)
- [Hướng dẫn chuyển Web App sang Mini App](https://stc-zmp.zdn.vn/zmp-docs/v3.10.0-sync-dts-to-docs.1/intro/convert-web-app-to-zalo-mini-app/)
- [Zalo Mini App Community (Facebook)](https://www.facebook.com/groups/zalominiapp)
