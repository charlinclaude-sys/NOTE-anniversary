[index.html](https://github.com/user-[sw.js](https://github.com/user-attachments/files/28846854/sw.js)attachments/files/28846834/index.html)
# NOconst CACHE_NAME = 'anniversaires-v1';
const FILES = [
  '/',
  '/index.html',
  '/manifest.json',
  '/icon-192.png',
  '/icon-512.png'
];

self.addEventListener('install', e => {
  e.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(FILES))
  );
  self.skipWaiting();
});

self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(cached => cached || fetch(e.request))
  );
});
TE-anniversary
une application retraçant les anniversaires d'une famille ou d'une ass[anniversaires-famille.zip](https://github.com/user-attachments/files/28846843/anniversaires-famille.zip)[manifest.json](https://github.com/user-attachments/files/28846845/manifest.json)
ociation
