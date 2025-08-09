# Быстрое развертывание Georgian Point

## Netlify (рекомендуется) ⚡

1. **Подготовка**:
   - Загрузите код в GitHub репозиторий
   - Зайдите на [netlify.com](https://netlify.com)

2. **Развертывание**:
   - Нажмите "New site from Git"
   - Выберите ваш GitHub репозиторий
   - Netlify автоматически определит настройки из `netlify.toml`
   - Нажмите "Deploy site"

3. **Готово!** Сайт будет доступен через ~2 минуты

## Vercel (альтернатива) 🔄

1. **Подготовка**:
   - Зайдите на [vercel.com](https://vercel.com)
   - Нажмите "New Project"

2. **Развертывание**:
   - Импортируйте GitHub репозиторий
   - Настройки определятся из `vercel.json`
   - Нажмите "Deploy"

## Настройки автоматические ✅

**Netlify**:
- Base: `client`
- Build: `npm install && npm run build`  
- Publish: `client/dist`
- Redirects: SPA поддержка

**Vercel**:
- Build: `cd client && npm install && npm run build`
- Output: `client/dist`
- Redirects: SPA поддержка

## Особенности 🌟

✅ Многоязычность (EN/RU/AZ)  
✅ Адаптивный дизайн  
✅ Быстрая загрузка  
✅ SEO оптимизация  
✅ Без зависимостей от сервера

---

**Контакты Georgian Point**:  
📍 Landau 14, Baku, Azerbaijan  
📞 +994 51 700 70 75