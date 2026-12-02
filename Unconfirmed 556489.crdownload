var V='seanav-v1',SHELL=['./','index.html','manifest.json','icon-192.png','icon-512.png'],TILE=/^https:\/\/(tile\.openstreetmap\.org|tiles\.openseamap\.org)\//;
self.addEventListener('install',function(e){e.waitUntil(caches.open(V).then(function(c){return c.addAll(SHELL)}).then(function(){return self.skipWaiting()}))});
self.addEventListener('activate',function(e){e.waitUntil(caches.keys().then(function(k){return Promise.all(k.filter(function(x){return x!==V&&x!=='tiles'}).map(function(x){return caches.delete(x)}))}).then(function(){return self.clients.claim()}))});
self.addEventListener('fetch',function(e){var r=e.request;if(r.method!=='GET')return;
 if(TILE.test(r.url)){e.respondWith(caches.open('tiles').then(function(c){return c.match(r.url).then(function(h){return h||fetch(r.url,{mode:'cors'}).then(function(res){if(res.ok)c.put(r.url,res.clone());return res}).catch(function(){return fetch(r)})})}));return}
 if(new URL(r.url).origin===location.origin){e.respondWith(fetch(r).then(function(res){var cp=res.clone();caches.open(V).then(function(c){c.put(r,cp)});return res}).catch(function(){return caches.match(r)}))}});
