# Tailwind CSS - Easy Guide for Your Website

## Tailwind CSS क्या है?
Tailwind CSS एक **utility-first CSS framework** है जो आपको pre-built classes देता है। आपको CSS लिखने की जरूरत नहीं, बस class names को HTML में लगा दो।

---

## **SPACING (जगह/अंतराल)**

### Padding (अंदर की जगह)
```html
<!-- p = padding (सभी तरफ) -->
<div class="p-4">        <!-- 4 unit padding सभी तरफ से -->
<div class="px-4">       <!-- left-right padding -->
<div class="py-4">       <!-- top-bottom padding -->
<div class="pt-4">       <!-- top padding -->
```

### Margin (बाहर की जगह)
```html
<!-- m = margin (सभी तरफ) -->
<div class="m-4">        <!-- 4 unit margin सभी तरफ से -->
<div class="mx-auto">    <!-- left-right margin = center में रखो -->
<div class="mb-4">       <!-- bottom margin = नीचे जगह -->
<div class="mt-2">       <!-- top margin = ऊपर जगह -->
```

---

## **TEXT (टेक्स्ट)**

### Font Size (टेक्स्ट का आकार)
```html
<h1 class="text-6xl">      <!-- बहुत बड़ा -->
<h2 class="text-4xl">      <!-- बड़ा -->
<h3 class="text-3xl">      <!-- बीच का -->
<p class="text-lg">        <!-- थोड़ा बड़ा -->
<p class="text-base">      <!-- normal -->
<p class="text-sm">        <!-- छोटा -->
```

### Font Weight (टेक्स्ट की गहराई)
```html
<div class="font-light">    <!-- हल्का -->
<div class="font-normal">   <!-- normal -->
<div class="font-bold">     <!-- गहरा -->
<div class="font-extrabold"> <!-- बहुत गहरा -->
```

### Text Alignment (टेक्स्ट की जगह)
```html
<div class="text-left">     <!-- बाईं तरफ -->
<div class="text-center">   <!-- बीच में -->
<div class="text-right">    <!-- दाईं तरफ -->
```

---

## **COLORS (रंग)**

### Text Color (टेक्स्ट का रंग)
```html
<div class="text-white">        <!-- सफेद -->
<div class="text-gray-600">     <!-- हल्का भूरा -->
<div class="text-amber-700">    <!-- गहरा भूरा -->
<div class="text-green-700">    <!-- गहरा हरा -->
<div class="text-red-500">      <!-- लाल -->
```

### Background Color (बैकग्राउंड रंग)
```html
<div class="bg-white">          <!-- सफेद बैकग्राउंड -->
<div class="bg-gray-50">        <!-- बहुत हल्का भूरा -->
<div class="bg-amber-100">      <!-- हल्का भूरा -->
<div class="bg-amber-700">      <!-- गहरा भूरा -->
```

---

## **LAYOUT (लेआउट)**

### Display
```html
<!-- display: flex = एक लाइन में items रखो -->
<div class="flex">
    <div>item 1</div>
    <div>item 2</div>
</div>

<!-- display: grid = rows और columns में रखो -->
<div class="grid grid-cols-3">
    <div>item 1</div>
    <div>item 2</div>
    <div>item 3</div>
</div>

<!-- display: block = नई लाइन में -->
<div class="block">

<!-- display: hidden = छिपा दो -->
<div class="hidden">
```

### Flexbox (एक लाइन में चीजें रखना)
```html
<!-- justify-between = दोनों edges पर रखो -->
<div class="flex justify-between">

<!-- justify-center = बीच में रखो -->
<div class="flex justify-center">

<!-- items-center = vertical center में रखो -->
<div class="flex items-center">

<!-- space-x-8 = horizontal gap (left-right में जगह) -->
<div class="flex space-x-8">
```

### Grid (rows और columns)
```html
<!-- grid-cols-1 = 1 column (phone के लिए) -->
<div class="grid grid-cols-1">

<!-- md:grid-cols-2 = tablet से 2 columns -->
<div class="grid grid-cols-1 md:grid-cols-2">

<!-- md:grid-cols-3 = tablet से 3 columns -->
<div class="grid grid-cols-1 md:grid-cols-3">

<!-- gap-8 = columns के बीच जगह -->
<div class="grid gap-8">
```

---

## **RESPONSIVE DESIGN (सभी devices के लिए)**

```html
<!-- hidden = हमेशा छिपा हो -->
<div class="hidden">

<!-- md:flex = tablet से ऊपर दिखो, phone पर छिपो -->
<div class="hidden md:flex">

<!-- md:hidden = tablet से छिपो, phone पर दिखो -->
<div class="md:hidden">

<!-- md:text-6xl = tablet से text बड़ा हो -->
<div class="text-3xl md:text-6xl">

<!-- md:grid-cols-3 = tablet से 3 columns -->
<div class="grid grid-cols-1 md:grid-cols-3">
```

---

## **BORDERS & CORNERS (सीमाएं और कोने)**

### Border
```html
<!-- border = 1px की सीमा -->
<div class="border">

<!-- border-gray-300 = हल्का भूरा सीमा -->
<div class="border border-gray-300">

<!-- border-t = सिर्फ ऊपर की सीमा -->
<div class="border-t">

<!-- border-l-4 = बाईं तरफ मोटी सीमा -->
<div class="border-l-4 border-amber-700">
```

### Rounded Corners (मुड़े हुए कोने)
```html
<!-- rounded = थोड़ा मुड़ा हुआ -->
<div class="rounded">

<!-- rounded-lg = ज्यादा मुड़ा हुआ -->
<div class="rounded-lg">

<!-- rounded-full = पूरी तरह गोल -->
<div class="rounded-full">
```

---

## **SHADOWS (छाया)**

```html
<!-- shadow-md = मध्यम छाया -->
<div class="shadow-md">

<!-- shadow-lg = गहरी छाया -->
<div class="shadow-lg">

<!-- hover:shadow-lg = mouse hover पर गहरी छाया -->
<div class="shadow-md hover:shadow-lg">
```

---

## **HOVER EFFECTS (Mouse hover करने पर)**

```html
<!-- hover:bg-gray-100 = mouse hover पर background बदल जाए -->
<div class="hover:bg-gray-100">

<!-- hover:text-amber-700 = mouse hover पर text color बदल जाए -->
<div class="hover:text-amber-700">

<!-- hover:shadow-lg = mouse hover पर shadow जुड़ जाए -->
<div class="hover:shadow-lg">

<!-- transition = smooth animation -->
<div class="hover:bg-gray-100 transition">
```

---

## **POSITIONING (जगह का position)**

```html
<!-- absolute = किसी निश्चित जगह पर रखो -->
<div class="absolute">

<!-- relative = relative position -->
<div class="relative">

<!-- sticky = scroll करते समय top पर रहे -->
<nav class="sticky top-0">

<!-- z-50 = सबसे ऊपर (सभी के आगे) -->
<div class="z-50">

<!-- top-0 = सबसे ऊपर -->
<div class="top-0">

<!-- left-4 = बाईं तरफ -->
<div class="left-4">
```

---

## **WIDTH & HEIGHT (चौड़ाई और ऊंचाई)**

```html
<!-- w-full = 100% width -->
<div class="w-full">

<!-- h-full = 100% height -->
<div class="h-full">

<!-- w-3 h-3 = 3 units चौड़ाई और ऊंचाई -->
<div class="w-3 h-3">

<!-- max-w-7xl = maximum 7xl width -->
<div class="max-w-7xl">

<!-- h-96 = 96 units ऊंचाई -->
<div class="h-96">

<!-- md:h-[500px] = tablet से 500px ऊंचाई -->
<div class="h-96 md:h-[500px]">
```

---

## **OPACITY (पारदर्शीपन)**

```html
<!-- opacity-100 = पूरी दिखाई (100% visible) -->
<div class="opacity-100">

<!-- opacity-50 = आधा दिखाई (50% visible) -->
<div class="opacity-50">

<!-- bg-opacity-75 = background का opacity 75% -->
<div class="bg-opacity-75">

<!-- hover:opacity-100 = mouse hover पर पूरी दिखाई -->
<div class="opacity-50 hover:opacity-100">
```

---

## **TRANSFORMS (आकार बदलना)**

```html
<!-- transform = transform को enable करो -->
<div class="transform">

<!-- -translate-x-1/2 = बाईं तरफ 50% move करो -->
<div class="transform -translate-x-1/2">

<!-- -translate-y-1/2 = ऊपर की ओर 50% move करो -->
<div class="transform -translate-y-1/2">

<!-- scale-110 = 110% आकार बढ़ा दो -->
<div class="scale-110">

<!-- hover:-translate-y-2 = mouse hover पर ऊपर move करो -->
<div class="hover:-translate-y-2">

<!-- duration-300 = 300ms में animation -->
<div class="transition duration-300">
```

---

## **OVERFLOW (extra content को क्या करो)**

```html
<!-- overflow-hidden = extra content को छिपा दो -->
<div class="overflow-hidden">

<!-- overflow-auto = extra होने पर scroll show करो -->
<div class="overflow-auto">
```

---

## **CURSOR (Mouse pointer)**

```html
<!-- cursor-pointer = pointer जैसा दिखे (click करने जैसा) -->
<button class="cursor-pointer">

<!-- hover:cursor-pointer = mouse hover पर pointer -->
<div class="hover:cursor-pointer">
```

---

## **COMMON COMBINATIONS (आमतौर पर use होने वाले)**

```html
<!-- Button Style -->
<button class="bg-amber-700 text-white px-4 py-2 rounded-lg font-bold hover:bg-amber-800 transition">
    Click Me
</button>

<!-- Card Style -->
<div class="bg-white p-8 rounded-lg shadow-md hover:shadow-lg transition">
    Content
</div>

<!-- Centered Container -->
<div class="max-w-7xl mx-auto px-4">
    Content
</div>

<!-- Flexbox Center -->
<div class="flex items-center justify-center h-full">
    Content
</div>

<!-- Grid 3 Columns (Responsive) -->
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>

<!-- Responsive Text -->
<h1 class="text-3xl md:text-5xl lg:text-6xl font-bold">
    Big Title
</h1>

<!-- Sticky Header -->
<nav class="sticky top-0 z-50 bg-white shadow-md">
    Navigation
</nav>
```

---

## **GRADIENTS (Gradient Background)**

```html
<!-- gradient top to bottom -->
<div class="bg-gradient-to-b from-amber-700 to-black">

<!-- gradient left to right -->
<div class="bg-gradient-to-r from-amber-50 to-amber-100">

<!-- gradient diagonal (top-left to bottom-right) -->
<div class="bg-gradient-to-br from-amber-50 to-amber-100">
```

---

## **SHORTCUT SIZES (Numbers)**
- 0 = 0px
- 1 = 0.25rem (4px)
- 2 = 0.5rem (8px)
- 3 = 0.75rem (12px)
- 4 = 1rem (16px)
- 6 = 1.5rem (24px)
- 8 = 2rem (32px)
- 12 = 3rem (48px)
- 16 = 4rem (64px)
- 96 = 24rem (384px)

---

## **COMMON MISTAKES (आम गलतियाँ)**

❌ **गलत:**
```html
<!-- नाम को अलग रखो -->
<div class="bg amber-700">     <!-- ❌ Wrong -->
<div class="bgamber-700">      <!-- ❌ Wrong -->
```

✅ **सही:**
```html
<!-- पूरा class नाम बिना space के -->
<div class="bg-amber-700">    <!-- ✅ Correct -->
```

---

## **Tips:**
1. **Developer को inspect करो** - F12 दबा कर देख सकते हो कि कौन से classes use हो रहे हैं
2. **Tailwind Documentation** - https://tailwindcss.com/ पर सभी classes देख सकते हो
3. **Mobile First** - पहले phone के लिए बनाओ, फिर `md:`, `lg:` से बड़े screens के लिए

---

अब आप आसानी से Tailwind CSS को समझ सकते हो! 🎉
