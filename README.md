# JavaScript Massiv Metodları - Tapşırıqlı Dərslik

Bu layihə JavaScript massiv metodlarını öyrətmək üçün hazırlanmış sadə bir veb dərslikdir.

## Layihə Quruluşu

- `method-array.html`: UI və tapşırıq yoxlama məntiqi
- `methods.json`: dərslərin məlumatları (metod adı, açıqlama, necə işləyir, nümunə və tapşırıq)

## Necə Başlatmaq Olar

`file://` ilə açdıqda brauzer `methods.json` faylını bloklaya bilər. Ona görə lokal server istifadə et.

### Variant 1: Python HTTP server

Terminalda layihə qovluğunda:

```powershell
py -m http.server 5500
```

Sonra brauzerdə aç:

```text
http://localhost:5500/method-array.html
```

### Variant 2: VS Code Live Server

1. `Live Server` əlavəsini quraşdır
2. `method-array.html` faylını `Open with Live Server` ilə aç

## Necə İstifadə Etmək Olar

1. İstədiyin metod kartını aç
2. Lazım olsa `Nümunəni Göstər` düyməsi ilə nümunəyə bax
3. Tapşırıq hissəsində yalnız çatışmayan kodu yaz
4. `İşlət` düyməsinə bas
5. Sistem cavabı yoxlayır:
   - düzdürsə nəticəni göstərir
   - səhvdirsə səbəbi və düzgün həlli göstərir

## Yeni Dərs Əlavə Etmək

`methods.json` faylında yeni obyekt əlavə et:

```json
{
  "name": "concat()",
  "description": "Massivləri birləşdirir.",
  "howItWorks": "Orijinalı dəyişmədən yeni massiv qaytarır.",
  "demoCode": "const arr = [1, 2, 3];\nreturn arr.concat([4, 5]);",
  "challenge": {
    "instruction": "[1, 2, 3] massivini [4, 5] ilə birləşdir və nəticəni qaytar.",
    "starterCode": "const arr = [1, 2, 3];\n// TODO\nreturn arr;",
    "methodMustInclude": ".concat(",
    "solutionCode": "const arr = [1, 2, 3];\nreturn arr.concat([4, 5]);"
  }
}
```

`starterCode` daxilində `// TODO` markeri varsa, istifadəçidən yalnız həmin hissəni yazması tələb olunur.
