# Alarm Clock

Repo của app Alarm Clock. Hiện có design token: các biến thiết kế của app Alarm Clock (iOS, khung 390 × 844), lấy từ trang [Foundation trong Figma](https://www.figma.com/design/QCq3ZnnHykyvZBrfL224ty/Alarm-Clock?node-id=315-6447). Lấy ngày 19/12/2026.

| Tệp | Dùng để |
|---|---|
| `design-tokens/tokens.json` | Nguồn gốc, giữ nguyên tên biến trong Figma. Sửa ở đây. |
| `design-tokens/tokens.css` | Biến CSS, tự sinh từ `tokens.json`. Không sửa tay. |
| `design-tokens/build.mjs` | Sinh lại `tokens.css` và báo lỗi nếu token trỏ sai. |

## Chọn token nào

Màu chia 3 cấp, cấp sau trỏ về cấp trước:

```
palette            semantic                  component
brand/500      →   surface/brand/primary →   cta/surface/primary
#f7792e            nền màu thương hiệu        nền nút chính
```

1. Đang làm một component có trong bảng **component** (nút, thẻ, chip, ô nhập...): dùng token component.
2. Đang làm màn hình hoặc phần chưa có token riêng: dùng token **semantic** theo vai trò (surface là nền, text là chữ, icon, stroke là viền, state là trạng thái).
3. Không dùng thẳng **palette** trên màn hình. Palette chỉ để hai cấp trên trỏ vào.

Khoảng cách dùng `gap & margin`, bo góc dùng `corner radius`, không dùng `root`. Chữ dùng cả kiểu chữ (ví dụ Label/l5), không ghép lẻ cỡ chữ với chiều cao dòng.

```css
@import './design-tokens/tokens.css';

.cta {
  background: var(--ac-cta-surface-primary);
  color: var(--ac-cta-text-icon-on-primary);
  padding: var(--ac-gap-margin-16);
  border-radius: var(--ac-corner-radius-full);
}
```

`tokens.css` không kèm font, dự án cần tự nạp Quicksand.

## Cập nhật khi Figma đổi

1. Sửa giá trị trong `tokens.json`.
2. Chạy `node design-tokens/build.mjs` (không cần cài gói nào).
3. Sửa bảng dưới đây nếu thêm, xoá hoặc đổi giá trị token, rồi commit cả ba tệp.

Cách viết trong `tokens.json`: `{palette.brand.500}` là trỏ tới token khác. Màu có `$extensions.mix` là màu gốc nhân độ mờ, `$value` là kết quả đã tính.

## Semantic (38)

Cột "Có trên màn" đánh dấu token đã gắn vào ít nhất một lớp ngoài trang Foundation, tính cả khi gắn qua token component. Ô trống nghĩa là đã khai báo nhưng chưa thấy gắn.

| Token Figma | Biến CSS | Trỏ tới | Giá trị | Có trên màn |
|---|---|---|---|---|
| surface/neutral/primary | `--ac-surface-neutral-primary` | `neutral/100` | `#f5f5f4` | ✓ |
| surface/neutral/second | `--ac-surface-neutral-second` | `white/0` × 70% | `#ffffffb3` | ✓ |
| surface/neutral/tertiary | `--ac-surface-neutral-tertiary` | `white/0` | `#ffffff` | ✓ |
| surface/neutral/overlay | `--ac-surface-neutral-overlay` | `white/300` × 20% | `#86868633` | ✓ |
| surface/neutral/inverse | `--ac-surface-neutral-inverse` | `neutral/900` | `#1c1917` | ✓ |
| surface/brand/primary | `--ac-surface-brand-primary` | `brand/500` | `#f7792e` | ✓ |
| surface/brand/secondary | `--ac-surface-brand-secondary` | `brand/50` | `#fff7ee` | ✓ |
| surface/brand/tertiary | `--ac-surface-brand-tertiary` | `brand/100` | `#feeed7` | ✓ |
| surface/brand/brand-overlay | `--ac-surface-brand-brand-overlay` | `brand/500` × 64% | `#f7792ea3` | ✓ |
| surface/brand/brand-overlay-accent | `--ac-surface-brand-brand-overlay-accent` | `brand/500` × 5% | `#f7792e0d` | ✓ |
| surface/alpha/primary | `--ac-surface-alpha-primary` | `white/0` × 80% | `#ffffffcc` | ✓ |
| surface/alpha/tertiary | `--ac-surface-alpha-tertiary` | `white/0` × 60% | `#ffffff99` | ✓ |
| surface/alpha/strong | `--ac-surface-alpha-strong` | `white/0` × 50% | `#ffffff80` | ✓ |
| surface/alpha/hilight | `--ac-surface-alpha-hilight` | `white/0` × 40% | `#ffffff66` |  |
| surface/alpha/muse | `--ac-surface-alpha-muse` | `white/900` × 3% | `#00000008` | ✓ |
| text/primary | `--ac-text-primary` | `neutral/900` | `#1c1917` | ✓ |
| text/secondary | `--ac-text-secondary` | `neutral/500` | `#78716c` | ✓ |
| text/tertiary | `--ac-text-tertiary` | `neutral/400` | `#a8a29e` | ✓ |
| text/brand-primary | `--ac-text-brand-primary` | `brand/500` | `#f7792e` | ✓ |
| text/brand-secondary | `--ac-text-brand-secondary` | `yellow/300` | `#f8c242` |  |
| text/placeholder | `--ac-text-placeholder` | `neutral/200` | `#e7e5e4` | ✓ |
| text/invese | `--ac-text-invese` | `white/0` | `#ffffff` | ✓ |
| icon/primary | `--ac-icon-primary` | `neutral/900` | `#1c1917` | ✓ |
| icon/secondary | `--ac-icon-secondary` | `neutral/500` | `#78716c` | ✓ |
| icon/tertiary | `--ac-icon-tertiary` | `neutral/400` | `#a8a29e` | ✓ |
| icon/brand-primary | `--ac-icon-brand-primary` | `brand/500` | `#f7792e` | ✓ |
| icon/brand-tertiary | `--ac-icon-brand-tertiary` | `yellow/300` | `#f8c242` |  |
| icon/invese | `--ac-icon-invese` | `white/0` | `#ffffff` | ✓ |
| stroke/neutral/primary | `--ac-stroke-neutral-primary` | `neutral/100` | `#f5f5f4` | ✓ |
| stroke/neutral/secondary | `--ac-stroke-neutral-secondary` | `neutral/50` | `#fafaf9` | ✓ |
| stroke/neutral/tertiary | `--ac-stroke-neutral-tertiary` | `neutral/150` | `#eeedec` | ✓ |
| stroke/neutral/light | `--ac-stroke-neutral-light` | `white/0` | `#ffffff` | ✓ |
| stroke/neutral/bottom-sheet | `--ac-stroke-neutral-bottom-sheet` | `white/200` × 20% | `#bfbfbf33` | ✓ |
| stroke/brand/primary | `--ac-stroke-brand-primary` | `brand/500` | `#f7792e` | ✓ |
| stroke/brand/secondary | `--ac-stroke-brand-secondary` | `brand/400` | `#f9964a` | ✓ |
| state/danger-secondary | `--ac-state-danger-secondary` | `brand/50` | `#fff7ee` | ✓ |
| state/danger | `--ac-state-danger` | `red/500` | `#ef4444` | ✓ |
| state/success | `--ac-state-success` | `green/500` | `#1db957` | ✓ |

## Component (42)

| Token Figma | Biến CSS | Trỏ tới | Giá trị | Có trên màn |
|---|---|---|---|---|
| cta/surface/primary | `--ac-cta-surface-primary` | `surface/brand/primary` | `#f7792e` | ✓ |
| cta/surface/secondary | `--ac-cta-surface-secondary` | `surface/brand/secondary` | `#fff7ee` | ✓ |
| cta/surface/disabled | `--ac-cta-surface-disabled` | `white/0` × 70% | `#ffffffb3` |  |
| cta/text - icon/on-primary | `--ac-cta-text-icon-on-primary` | `white/0` | `#ffffff` | ✓ |
| cta/text - icon/secondary | `--ac-cta-text-icon-secondary` | `text/brand-primary` | `#f7792e` |  |
| cta/text - icon/disabled | `--ac-cta-text-icon-disabled` | `text/tertiary` | `#a8a29e` |  |
| cta/stroke/secondary | `--ac-cta-stroke-secondary` | `stroke/brand/primary` | `#f7792e` | ✓ |
| card/surface | `--ac-card-surface` | `white/100` | `#fffefa` | ✓ |
| card/stroke | `--ac-card-stroke` | `stroke/neutral/tertiary` | `#eeedec` | ✓ |
| chip/surface-default | `--ac-chip-surface-default` | `white/100` | `#fffefa` |  |
| chip/surface-selected | `--ac-chip-surface-selected` | `surface/brand/secondary` | `#fff7ee` |  |
| chip/stroke-default | `--ac-chip-stroke-default` | `stroke/neutral/tertiary` | `#eeedec` |  |
| chip/stroke-selected | `--ac-chip-stroke-selected` | `stroke/brand/primary` | `#f7792e` |  |
| chip/text-default | `--ac-chip-text-default` | `text/secondary` | `#78716c` | ✓ |
| chip/text-selected | `--ac-chip-text-selected` | `text/brand-primary` | `#f7792e` |  |
| toggle/track-on | `--ac-toggle-track-on` | `surface/brand/primary` | `#f7792e` |  |
| toggle/track-off | `--ac-toggle-track-off` | `surface/neutral/second` | `#ffffffb3` |  |
| toggle/thumb | `--ac-toggle-thumb` | `white/0` | `#ffffff` | ✓ |
| input/surface | `--ac-input-surface` | `white/100` | `#fffefa` |  |
| input/stroke-default | `--ac-input-stroke-default` | `stroke/neutral/tertiary` | `#eeedec` |  |
| input/stroke-focus | `--ac-input-stroke-focus` | `stroke/brand/primary` | `#f7792e` |  |
| input/text | `--ac-input-text` | `text/primary` | `#1c1917` | ✓ |
| input/placeholder | `--ac-input-placeholder` | `text/placeholder` | `#e7e5e4` |  |
| option-card/surface | `--ac-option-card-surface` | `white/100` | `#fffefa` | ✓ |
| option-card/surface-selected | `--ac-option-card-surface-selected` | `surface/brand/secondary` | `#fff7ee` |  |
| option-card/stroke-default | `--ac-option-card-stroke-default` | `stroke/neutral/tertiary` | `#eeedec` | ✓ |
| option-card/stroke-selected | `--ac-option-card-stroke-selected` | `stroke/brand/primary` | `#f7792e` | ✓ |
| option-card/text | `--ac-option-card-text` | `text/primary` | `#1c1917` |  |
| progress/track | `--ac-progress-track` | `white/100` | `#fffefa` | ✓ |
| progress/fill | `--ac-progress-fill` | `surface/brand/primary` | `#f7792e` | ✓ |
| status-pill/surface | `--ac-status-pill-surface` | `white/100` | `#fffefa` | ✓ |
| status-pill/stroke | `--ac-status-pill-stroke` | `stroke/brand/primary` | `#f7792e` | ✓ |
| status-pill/dot | `--ac-status-pill-dot` | `surface/brand/primary` | `#f7792e` | ✓ |
| status-pill/text | `--ac-status-pill-text` | `text/secondary` | `#78716c` | ✓ |
| signature-pad/surface | `--ac-signature-pad-surface` | `white/100` | `#fffefa` | ✓ |
| signature-pad/ink | `--ac-signature-pad-ink` | `text/primary` | `#1c1917` |  |
| mission/preview-surface | `--ac-mission-preview-surface` | `surface/neutral/inverse` | `#1c1917` | ✓ |
| mission/preview-text | `--ac-mission-preview-text` | `white/0` | `#ffffff` | ✓ |
| mission/preview-accent | `--ac-mission-preview-accent` | `text/brand-primary` | `#f7792e` | ✓ |
| bottom-sheet/surface | `--ac-bottom-sheet-surface` | `white/100` | `#fffefa` |  |
| bottom-sheet/handle | `--ac-bottom-sheet-handle` | `stroke/neutral/bottom-sheet` | `#bfbfbf33` |  |
| stepper/surface | `--ac-stepper-surface` | `white/200` | `#bfbfbf` | ✓ |

## Palette (44)

| Nhóm | Các bậc |
|---|---|
| white | 0 `#ffffff`, 100 `#fffefa`, 200 `#bfbfbf`, 300 `#868686`, 400 `#737373`, 500 `#545454`, 600 `#363636`, 700 `#1b1b1b`, 800 `#050505`, 900 `#000000` |
| neutral | 50 `#fafaf9`, 100 `#f5f5f4`, 150 `#eeedec`, 200 `#e7e5e4`, 300 `#d6d3d1`, 400 `#a8a29e`, 500 `#78716c`, 600 `#57534e`, 700 `#44403c`, 800 `#292524`, 900 `#1c1917` |
| brand | 50 `#fff7ee`, 100 `#feeed7`, 200 `#fcd8ae`, 300 `#fbbc7c`, 400 `#f9964a`, 500 `#f7792e`, 600 `#e87126`, 700 `#c05c1f`, 800 `#994217`, 900 `#7b3118` |
| yellow | 50 `#fefbec`, 100 `#fdf4ca`, 200 `#f9d55f`, 300 `#f8c242`, 400 `#f2a131`, 500 `#d77b25`, 600 `#b2571d`, 700 `#914319`, 800 `#773817` |
| red | 200 `#f7a1a1`, 500 `#ef4444` |
| green | 500 `#1db957`, 600 `#16a34a` |

## Kích thước (53)

| Nhóm | Biến CSS | Các giá trị |
|---|---|---|
| root | `--ac-root-*` | 0, 2, 4, 6, 8, 12, 16, 20, 24, 28, 32, 40, 48, 64, 80 |
| gap & margin | `--ac-gap-margin-*` | 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80 |
| corner radius | `--ac-corner-radius-*` | 4, 6, 8, 12, 16, 20, 24, 28, 32, full (full = 9999) |
| border | `--ac-border-*` | 1, 2 |
| opacity | `--ac-opacity-*` | 3%, 5%, 10%, 20%, 30%, 40%, 50%, 60%, 70%, 80% |
| layout/ios | `--ac-layout-ios-*` | width 390, height 844, safe-area-top 47, safe-area-bottom 34, margin 16 |

Lưới màn hình: 4 cột, lề 16, khoảng giữa cột 16. Trên máy thật, lấy safe area từ hệ thống thay vì gán cứng 47 và 34.

## Kiểu chữ (32)

| Kiểu trong Figma | Class CSS | Font | Cỡ / cao dòng (px) | Giãn chữ (px) |
|---|---|---|---|---|
| Heading/h1 | `.ac-heading-h1` | Quicksand 700 | 40 / 50 | 0.5 |
| Heading/h2 | `.ac-heading-h2` | Quicksand 700 | 34 / 40 | 0.5 |
| Heading/h3 | `.ac-heading-h3` | Quicksand 700 | 28 / 34 | 0.5 |
| Heading/h4 | `.ac-heading-h4` | Quicksand 700 | 24 / 30 | 0.5 |
| Heading/h5 | `.ac-heading-h5` | Quicksand 700 | 20 / 24 | 0.5 |
| Heading/h6 | `.ac-heading-h6` | Quicksand 700 | 16 / 20 | 0.5 |
| Heading/h6-body | `.ac-heading-h6-body` | Quicksand 700 | 16 / 24 | 0 |
| Heading/h7 | `.ac-heading-h7` | Quicksand 700 | 14 / 20 | 0.5 |
| Body/b1 | `.ac-body-b1` | Quicksand 500 | 36 / 40 | 0.5 |
| Body/b2 | `.ac-body-b2` | Quicksand 500 | 24 / 34 | 0 |
| Body/b3 | `.ac-body-b3` | Quicksand 500 | 20 / 30 | 0 |
| Body/b18 | `.ac-body-b18` | Quicksand 500 | 18 / 26 | 0 |
| Body/b4 | `.ac-body-b4` | Quicksand 500 | 16 / 24 | 0 |
| Body/b5 | `.ac-body-b5` | Quicksand 500 | 14 / 20 | 0 |
| Body/b6 | `.ac-body-b6` | Quicksand 500 | 12 / 18 | 0 |
| Body/b7 | `.ac-body-b7` | Quicksand 500 | 11 / 16 | 0.5 |
| Body/b8 | `.ac-body-b8` | SF Pro 400 | 10 / 14 | 0 |
| Label/l0 | `.ac-label-l0` | Quicksand 600 | 36 / 40 | 0 |
| Label/l1 | `.ac-label-l1` | Quicksand 600 | 32 / 40 | 0 |
| Label/l2 | `.ac-label-l2` | Quicksand 600 | 24 / 34 | 0 |
| Label/l3 | `.ac-label-l3` | Quicksand 600 | 20 / 30 | 0 |
| Label/l18 | `.ac-label-l18` | Quicksand 600 | 18 / 26 | 0 |
| Label/l4 | `.ac-label-l4` | Quicksand 600 | 16 / 24 | 0 |
| Label/l5 | `.ac-label-l5` | Quicksand 600 | 14 / 20 | 0 |
| Label/l6 | `.ac-label-l6` | Quicksand 600 | 12 / 18 | 0 |
| Label/l7 | `.ac-label-l7` | Quicksand 600 | 11 / 16 | 0 |
| Label/l8 | `.ac-label-l8` | Quicksand 600 | 10 / 14 | 0 |
| Button/sm16 | `.ac-button-sm16` | Quicksand 600 | 16 / 24 | 0 |
| Button/md14 | `.ac-button-md14` | Quicksand 600 | 14 / 20 | 0 |
| Custom/size54 | `.ac-custom-size54` | Quicksand 700 | 54 / 72 | 0 |
| Custom/size72 | `.ac-custom-size72` | Quicksand 700 | 72 / 96 | 0 |
| Custom/size90 | `.ac-custom-size90` | Quicksand 700 | 90 / 108 | 0 |

Các biến lẻ (`font-size/*`, `line-height/*`, `letter-spacing/*`, `font .../*`, tổng 49) nằm trong `tokens.json`.

**Dễ nhầm:** số trong tên `line-height/*` là cỡ chữ đi kèm, không phải chiều cao dòng. Ví dụ `line-height/16px` có giá trị 24.

## Hiệu ứng (3)

| Tên ở trang Foundation | Tên style trong Figma | Class CSS | Gồm |
|---|---|---|---|
| effect/card | Dropdown/card | `.ac-effect-card` | blur nền 24, bóng trong trắng 85% |
| effect/dropdown | Dropdown/glass | `.ac-effect-dropdown` | blur nền 24, bóng trong trắng 85%, bóng ngoài nâu xám 40% |
| effect/card-onboarding | Dropdown/base | `.ac-effect-card-onboarding` | hai bóng đen 6%, trên và dưới |

Blur nền 24 trong Figma tương ứng `blur(12px)` trong CSS, `build.mjs` đã đổi sẵn.

## Điểm cần lưu ý trong tệp Figma

- **Chỉ có Light mode.** Trang Foundation có khung Dark mode, nhưng bộ biến chỉ có một mode nên chưa có giá trị tối để khai báo.
- **Tên giữ đúng như Figma, kể cả chỗ sai chính tả**, để tra hai bên khớp nhau: `text/invese`, `icon/invese` (inverse), `surface/alpha/hilight` (highlight), `surface/neutral/second` (secondary).
- **`white/*` không phải toàn màu trắng.** Nhóm này chạy từ trắng (0) tới đen (900).
- **`toggle/track-off`** trong Figma đang trỏ tới `surface/neutral/secondary` đã xoá. Ở đây trỏ sang `surface/neutral/second`, cùng giá trị.
- **`surface/brand/brand-overlay`** dùng độ mờ 64% từ thư viện ngoài, nên ghi thẳng 0.64.
- **`state/danger-secondary`** đang là cam nhạt (`brand/50`), không phải đỏ nhạt.

Một số lớp trong Figma còn gắn biến đã xoá. Nếu gặp, dùng token thay thế:

| Biến đã xoá | Dùng thay |
|---|---|
| base/white | Giá trị thật là đen `#000000`, không phải trắng. Hỏi lại designer. |
| base/black | `white/900` (`#000000`) |
| surface/neutral/primary 2 | `card/surface` (`#fffefa`) |
| surface/neutral/secondary | `surface/neutral/second` |
| Icon/icon-danger | `state/danger` |
| Button/button-primary | `cta/surface/primary` |
| effect/shadow-dropdown | `#78716c` 40%, đã có trong effect/dropdown |
| effect/shadow-action-button | `#fbbc7c` 80%, chưa có token thay |
| Spacing/spacing-01 đến 04 | `gap & margin/4`, `8`, `12`, `16` |
