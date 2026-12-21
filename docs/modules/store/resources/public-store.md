---
sidebar_position: 3
title: Public mağaza kataloqu
---

# Public mağaza kataloqu

Onlayn mağaza saytının (storefront) oxuduğu açıq endpointlər: mağaza parametrləri, ana səhifə, kateqoriyalar və məhsullar. Yalnız dərc edilmiş, aktiv və satışa açıq məhsullar qaytarılır.

:::info Kontekst
Token tələb olunmur · `{store}` — mağazanın `slug` dəyəri · limit: dəqiqədə 120 sorğu
:::

## Məhsul field-ləri

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Məhsulun identifikatorudur. |
| `name` | string | Məhsulun adı. |
| `description` | string/null | Məhsul təsviri. |
| `category_id` | UUID/null | Kateqoriyanın identifikatoru. |
| `category` | object/null | Kateqoriya: `{id, name}`. |
| `price` | decimal string | Mağaza filialı üzrə satış qiyməti. |
| `old_price` | null | Hazırda həmişə `null`. |
| `image` | string/null | Əsas şəklin URL-i. |
| `images` | string[] | Bütün şəkillərin (böyük ölçü) URL-ləri. |
| `image_variants` | object/null | Əsas şəklin `thumbnail`, `card`, `large` ölçüləri. |
| `image_gallery` | object[] | Hər şəkil üçün `id`, `thumbnail`, `card`, `large`. |
| `tags` | array | Hazırda həmişə boşdur. |
| `delivery_info` | null | Hazırda həmişə `null`. |
| `tracks_inventory` | boolean | Məhsulun stoku izlənirmi. |
| `available_quantity` | decimal string | Mağaza anbarında satıla bilən miqdar (ehtiyat çıxılmaqla). |
| `is_available` | boolean | Məhsul hazırda alına bilərmi. |

## Endpointlər

### Mağaza parametrləri

**Endpoint** · `GET /api/store/v1/{store}/settings`

Mağazanın adı, logosu, bannerləri və stok siyasətini qaytarır.

**İcazə** · Public

**Request JSON**

```json
{
  "headers": {},
  "path": {
    "store": "numune-magaza"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "home_content_supported": true,
    "slug": "numune-magaza",
    "name": "Nümunə mağaza",
    "description": "Sintetik nümunə təsviri",
    "logo": "https://cdn.example.test/store/logo.png",
    "banner": "https://cdn.example.test/store/banner-1.jpg",
    "banners": [
      "https://cdn.example.test/store/banner-1.jpg"
    ],
    "out_of_stock_policy": "show_disabled"
  }
}
```

**Xətalar** · `404` — mağaza tapılmır və ya aktiv deyil (`STORE_NOT_FOUND`); `429` — sorğu limiti aşılıb.

### Ana səhifə

**Endpoint** · `GET /api/store/v1/{store}/home`

Aktiv bannerləri və məhsul bölmələrini (sections) sıra ilə qaytarır. Banner linki `product`, `category`, `external` və ya `null` ola bilər.

**İcazə** · Public

**Request JSON**

```json
{
  "headers": {},
  "path": {
    "store": "numune-magaza"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "banners": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "image": "https://cdn.example.test/store/banner-1.jpg",
        "alt_text": "Yeni məhsullar",
        "link": {
          "type": "category",
          "id": "33333333-3333-4333-8333-333333333333"
        }
      }
    ],
    "sections": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "name": "Yeni gələnlər",
        "products": [
          {
            "id": "44444444-4444-4444-8444-444444444444",
            "name": "Qəhvə 250 q",
            "description": "Sintetik məhsul təsviri",
            "category_id": "33333333-3333-4333-8333-333333333333",
            "category": {
              "id": "33333333-3333-4333-8333-333333333333",
              "name": "İçkilər"
            },
            "price": "12.50",
            "old_price": null,
            "image": "https://cdn.example.test/products/coffee-large.jpg",
            "images": [
              "https://cdn.example.test/products/coffee-large.jpg"
            ],
            "image_variants": {
              "thumbnail": "https://cdn.example.test/products/coffee-thumb.jpg",
              "card": "https://cdn.example.test/products/coffee-card.jpg",
              "large": "https://cdn.example.test/products/coffee-large.jpg"
            },
            "image_gallery": [
              {
                "id": "55555555-5555-4555-8555-555555555555",
                "thumbnail": "https://cdn.example.test/products/coffee-thumb.jpg",
                "card": "https://cdn.example.test/products/coffee-card.jpg",
                "large": "https://cdn.example.test/products/coffee-large.jpg"
              }
            ],
            "tags": [],
            "delivery_info": null,
            "tracks_inventory": true,
            "available_quantity": "8.00000000",
            "is_available": true
          }
        ]
      }
    ]
  }
}
```

**Xətalar** · `404` — mağaza tapılmır; `429` — sorğu limiti aşılıb.

### Kateqoriyalar

**Endpoint** · `GET /api/store/v1/{store}/categories`

Mağazada ən azı bir məhsulu olan aktiv kateqoriyaları ada görə qaytarır.

**İcazə** · Public

**Request JSON**

```json
{
  "headers": {},
  "path": {
    "store": "numune-magaza"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": [
    {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "İçkilər",
      "parent_id": null
    }
  ]
}
```

**Xətalar** · `404` — mağaza tapılmır; `429` — sorğu limiti aşılıb.

### Məhsulları siyahıla

**Endpoint** · `GET /api/store/v1/{store}/products`

Mağaza məhsullarını filter və sıralama ilə qaytarır.

**İcazə** · Public

Query: `q` — ad, təsvir və ya barkod üzrə axtarış; `category_id`; `price_min`, `price_max`; `sort` (`name`, `price`; default `name`); `direction` (`asc`, `desc`); `page`; `per_page` (maks. 100).

**Request JSON**

```json
{
  "headers": {},
  "path": {
    "store": "numune-magaza"
  },
  "query": {
    "q": "qəhvə",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "price_min": 1,
    "price_max": 50,
    "sort": "price",
    "direction": "asc",
    "page": 1,
    "per_page": 24
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": [
    {
  "id": "44444444-4444-4444-8444-444444444444",
  "name": "Qəhvə 250 q",
  "description": "Sintetik məhsul təsviri",
  "category_id": "33333333-3333-4333-8333-333333333333",
  "category": {
    "id": "33333333-3333-4333-8333-333333333333",
    "name": "İçkilər"
  },
  "price": "12.50",
  "old_price": null,
  "image": "https://cdn.example.test/products/coffee-large.jpg",
  "images": [
    "https://cdn.example.test/products/coffee-large.jpg"
  ],
  "image_variants": {
    "thumbnail": "https://cdn.example.test/products/coffee-thumb.jpg",
    "card": "https://cdn.example.test/products/coffee-card.jpg",
    "large": "https://cdn.example.test/products/coffee-large.jpg"
  },
  "image_gallery": [
    {
      "id": "55555555-5555-4555-8555-555555555555",
      "thumbnail": "https://cdn.example.test/products/coffee-thumb.jpg",
      "card": "https://cdn.example.test/products/coffee-card.jpg",
      "large": "https://cdn.example.test/products/coffee-large.jpg"
    }
  ],
  "tags": [],
  "delivery_info": null,
  "tracks_inventory": true,
  "available_quantity": "8.00000000",
  "is_available": true
}
  ],
  "links": {
    "first": "https://<api-host>/api/store/v1/numune-magaza/products?page=1",
    "last": "https://<api-host>/api/store/v1/numune-magaza/products?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 24,
    "total": 1
  }
}
```

**Xətalar** · `404` — mağaza tapılmır; `422` — query validation; `429` — sorğu limiti aşılıb.

### Məhsulu oxu

**Endpoint** · `GET /api/store/v1/{store}/products/{product}`

Bir mağaza məhsulunu qaytarır. `{product}` UUID olmalıdır.

**İcazə** · Public

**Request JSON**

```json
{
  "headers": {},
  "path": {
    "store": "numune-magaza",
    "product": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Qəhvə 250 q",
    "description": "Sintetik məhsul təsviri",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "İçkilər"
    },
    "price": "12.50",
    "old_price": null,
    "image": "https://cdn.example.test/products/coffee-large.jpg",
    "images": [
      "https://cdn.example.test/products/coffee-large.jpg"
    ],
    "image_variants": {
      "thumbnail": "https://cdn.example.test/products/coffee-thumb.jpg",
      "card": "https://cdn.example.test/products/coffee-card.jpg",
      "large": "https://cdn.example.test/products/coffee-large.jpg"
    },
    "image_gallery": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "thumbnail": "https://cdn.example.test/products/coffee-thumb.jpg",
        "card": "https://cdn.example.test/products/coffee-card.jpg",
        "large": "https://cdn.example.test/products/coffee-large.jpg"
      }
    ],
    "tags": [],
    "delivery_info": null,
    "tracks_inventory": true,
    "available_quantity": "8.00000000",
    "is_available": true
  }
}
```

**Xətalar** · `404` — mağaza və ya məhsul tapılmır (məhsul dərc edilməyib, aktiv deyil və s.); `429` — sorğu limiti aşılıb.
