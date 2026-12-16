# NODEJS

## TABLE OF CONTENTS

-   [GUIDE: OSS](#guide-oss)

-   [GUIDE: ONLINE](#guide-online)

-   [GUIDE: STRUCTURE](#guide-structure)

-   [VERSION MANAGER](#version-manager)

-   [PACKAGE MANAGER](#package-manager)

-   [RUNTIME](#runtime)

-   [SANDBOX](#sandbox)

-   [BUNDLER / BUILDER](#bundler--builder)

-   [UTILS: TYPESCRIPT EXEC](#utils-typescript-exec)

-   [STARTER / EXAMPLE / TEMPLATE](#starter--example--template)

-   [LIST](#list)

-   [HOSTING: APP](#hosting-app)

-   [UTILS: NPM](#utils-npm)

-   [UTILS: DEVTOOLS](#utils-devtools)

-   [UTILS: STATIC ANALYSIS](#utils-static-analysis)

-   [UTILS: SECURITY](#utils-security)

-   [UTILS: CLEAN / KILL](#utils-clean--kill)

-   [UTILS: ALL](#utils-all)

-   [UTILS: ARRAY](#utils-array)

-   [UTILS: LINK](#utils-link)

-   [MONITORING / LOGGING / DEBUGGING / TRACING](#monitoring--logging--debugging--tracing)

-   [LIBS: ALL](#libs-all)

-   [LIBS: TESTING](#libs-testing)

-   [LIBS: VIDEO EDITING / AUDIO](#libs-video-editing--audio)

-   [LIBS: IMAGES / SVG / PNG / JPG](#libs-images--svg--png--jpg)

-   [LIBS: DATA OBJECT / DATA TYPE / BUFFER](#libs-data-object--data-type--buffer)

-   [LIBS: WORKER MULTI THREAD / PROCESS / EXECUTION](#libs-worker-multi-thread--process--execution)

-   [LIBS: UNIT TESTING](#libs-unit-testing)

-   [LIBS: REGEX / BLOG](#libs-regex--blog)

-   [LIBS: HTTP / ALL](#libs-http--all)

-   [LIBS: HTTP / SSE / SERVER SENT EVENT](#libs-http--sse--server-sent-event)

-   [LIBS: USB](#libs-usb)

-   [LIBS: FILES](#libs-files)

-   [LIBS: DOM](#libs-dom)

-   [LIBS: SERVERLESS](#libs-serverless)

-   [LIBS: REQUEST](#libs-request)

-   [LIBS: QUEUE](#libs-queue)

-   [LIBS: JOB / SCHEDULER / SCHEDULING](#libs-job--scheduler--scheduling)

-   [LIBS: CRON](#libs-cron)

-   [LIBS: GPU](#libs-gpu)

-   [LIBS: BULK](#libs-bulk)

-   [LIBS: TESTING](#libs-testing-1)

-   [LIBS: ENV](#libs-env)

-   [LIBS: AUTH / OIDC](#libs-auth--oidc)

-   [LIBS: PROMISE](#libs-promise)

-   [LIBS: KEYS](#libs-keys)

-   [LIBS: CACHE](#libs-cache)

-   [LIBS: AI](#libs-ai)

-   [LIBS: CROSS LANGUAGES](#libs-cross-languages)

-   [LIBS: BROKER / SUBSCRIPTION](#libs-broker--subscription)

-   [LIBS: DATABASE / DB: PRISMA](#libs-database--db-prisma)

-   [LIBS: DATABASE / ORM](#libs-database--orm)

-   [LIBS: DATABASE / DB](#libs-database--db)

-   [LIBS: CLI / PROMPTS](#libs-cli--prompts)

-   [LIBS: INSTALL / COMPILE](#libs-install--compile)

-   [LIBS: GAME](#libs-game)

-   [SERVER: PROXY](#server-proxy)

-   [SERVER: EXPRESS/ITTY](#server-expressitty)

-   [SERVER: PROCESS](#server-process)

-   [SERVER: INFRA](#server-infra)

-   [SERVER: EDGES](#server-edges)

-   [SERVER: RTC](#server-rtc)

-   [SDK / WRAPPER](#sdk--wrapper)

-   [FRAMEWORKS](#frameworks)

-   [ESM / MODULES](#esm--modules)

    -   [LIB](#lib)
    -   [NOTES](#notes)
    -   [ARTICLES](#articles)

-   [NODE UPDATE WINDOWS](#node-update-windows)

-   [NPM / PNPM](#npm--pnpm)

    -   [Secure](#secure)
    -   [Helper](#helper)
    -   [Clean](#clean)
    -   [Versions](#versions)

## GUIDE: OSS

-   <https://github.com/fraxken/ebook_nodejs>
-   <https://github.com/microsoft/nodejs-guidelines>
-   <https://github.com/platformatic/node-masterclass>
-   <https://github.com/goldbergyoni/nodebestpractices>
-   <https://github.com/platformatic/the-high-performance-node-workshop>

## GUIDE: ONLINE

-   <https://nodejstoolbox.com/>
-   <https://www.taoofnode.com/>
-   <https://nodejs.org/en/blog>
-   <https://alexkondov.com/tao-of-node/>
-   <https://kashw1n.com/blog/nodejs-2025/>
-   <https://flaviocopes.com/node-builtins/>
-   <https://blog.val.town/gardening-dependencies>
-   <https://blog.bitsrc.io/npm-tips-and-tricks-24c5e9defea6>
-   <https://43081j.com/2026/03/three-pillars-of-javascript-bloat>
-   <https://nodesource.com/blog/nine-fantastic-utilities-for-the-node-js-developer>
-   <https://nemethgergely.com/nodejs-best-practices-how-to-become-a-better-developer-in-2018/>
-   <https://developerehsan.medium.com/10-mind-blowing-node-js-features-that-make-it-unstoppable-86a5e98e2fc2>

## GUIDE: STRUCTURE

-   <https://softwareontheroad.com/ideal-nodejs-project-structure/>
-   <https://medium.com/@maitrijoshi1710/stop-writing-messy-backends-the-proper-node-js-project-structure-explained-aff5fe44006c>

## VERSION MANAGER

-   <https://github.com/coreybutler/nvm-windows>
-   <https://github.com/asdf-vm/asdf-nodejs/>
-   <https://github.com/volta-cli/volta>
-   <https://github.com/nvm-sh/nvm>
-   <https://github.com/Schniz/fnm>
-   <https://github.com/pnpm/pnpm>
-   <https://github.com/fredrb/nv>
-   <https://github.com/jdx/mise>
-   <https://github.com/tj/n>

## PACKAGE MANAGER

-   <https://github.com/frehner/modern-guide-to-packaging-js-library>
-   <https://github.com/matiasah/npm-dependency-exclusion>
-   <https://github.com/web-infra-dev/modern.js>
-   <https://github.com/cachix/cachix-action>
-   <https://github.com/time-loop/only-allow>
-   <https://github.com/npmgraph/npmgraph>
-   <https://github.com/Thinkmill/manypkg>
-   <https://github.com/cnpm/npminstall>
-   <https://github.com/SukkaW/nolyfill>
-   <https://github.com/moonrepo/proto>
-   <https://github.com/vltpkg/vltpkg>
-   <https://github.com/yarnpkg/berry>
-   <https://github.com/endevco/aube>
-   <https://github.com/lirantal/npq>
-   <https://github.com/pnpm/pacquet>
-   <https://github.com/jdalton/upm>
-   <https://github.com/oven-sh/bun>
-   <https://github.com/ije/esm.sh>
-   <https://github.com/pnpm/pnpm>
-   <https://github.com/unjs/nypm>
-   <https://github.com/wclr/yalc>
-   <https://github.com/jdx/aube>
-   <https://github.com/antfu/ni>

## RUNTIME

-   <https://github.com/nubjs/nub>
-   <https://github.com/nodejs/node>
-   <https://github.com/oven-sh/bun>
-   <https://github.com/6over3/hako>
-   <https://github.com/typenoon/tsn>
-   <https://github.com/PerryTS/perry>
-   <https://github.com/denoland/deno>
-   <https://github.com/elide-dev/elide>
-   <https://github.com/Samsung/escargot>
-   <https://github.com/ScelarOrg/Nodepod>
-   <https://github.com/macaly/almostnode>
-   <https://github.com/bluejs-team/Bluejs>
-   <https://github.com/sproutboat/sproutd>
-   <https://github.com/vercel-labs/scriptc>
-   <https://github.com/lucid-softworks/lumen>
-   <https://github.com/JetCrabCollab/JetCrab>

## SANDBOX

-   <https://github.com/bluelibs/sandboxify>

## BUNDLER / BUILDER

-   <https://github.com/umijs/mako>
-   <https://github.com/yao-pkg/pkg>
-   <https://github.com/vitejs/vite>
-   <https://github.com/isaacs/tshy>
-   <https://github.com/vercel/turbo>
-   <https://github.com/farm-fe/farm>
-   <https://github.com/unjs/unbuild>
-   <https://github.com/nodejs/amaro>
-   <https://github.com/unjs/unimport>
-   <https://github.com/rollup/rollup>
-   <https://github.com/unjs/unplugin>
-   <https://github.com/huozhi/bunchee>
-   <https://github.com/rolldown/tsdown>
-   <https://github.com/colinhacks/zshy>
-   <https://github.com/swc-project/swc>
-   <https://github.com/unjs/webpackbar>
-   <https://github.com/rolldown/rolldown>
-   <https://github.com/privatenumber/tsx>
-   <https://github.com/mongodb-js/boxednode>
-   <https://github.com/DataDog/build-plugins>
-   <https://github.com/btd/rollup-plugin-visualizer>
-   <https://github.com/bddjr/vite-plugin-singlefile-compression>

## UTILS: TYPESCRIPT EXEC

-   <https://github.com/unjs/jiti>
-   <https://github.com/poppinss/ts-exec>
-   <https://github.com/TypeStrong/ts-node>

## STARTER / EXAMPLE / TEMPLATE

-   <https://github.com/9renpoto/.59-node>
-   <https://github.com/santiq/bulletproof-nodejs>
-   <https://github.com/bennycode/ts-node-starter>
-   <https://github.com/jhoset/nodejs-spotify-server>
-   <https://github.com/vitorsalgado/create-nodejs-ts>
-   <https://github.com/joyco-studio/library-template>
-   <https://github.com/mkosir/typeorm-express-typescript>
-   <https://github.com/ToniR7/express-typescript-starter>
-   <https://github.com/bezkoder/node-js-mssql-crud-example>
-   <https://github.com/ljlm0402/typescript-express-starter>
-   <https://github.com/studiohyperdrive/nodejs-boilerplate>
-   <https://github.com/xddq/nodejs-typescript-modern-starter>
-   <https://github.com/JoshuaKGoldberg/create-typescript-app>
-   <https://github.com/bluesky-social/statusphere-example-app>
-   <https://github.com/seanpmaxwell/express-generator-typescript>
-   <https://github.com/meysamhadeli/booking-microservices-express-js/>
-   <https://github.com/invtfl-yuvraj/express-ts-production-ready-setup>
-   <https://github.com/AlbertHernandez/express-typescript-service-template>
-   <https://github.com/Moro-JS/examples>

## LIST

-   <https://github.com/unjs>
-   <https://github.com/sindresorhus/awesome-nodejs>
-   <https://github.com/lirantal/awesome-nodejs-security>
-   <https://github.com/bcoe/awesome-cross-platform-nodejs>
-   <https://github.com/parro-it/awesome-micro-npm-packages>
-   <https://dev.to/madza/73-awesome-npm-packages-for-productivity-19p8>
-   <https://www.prisma.io/dataguide/database-tools/top-nodejs-orms-query-builders-and-database-libraries-in-2020>

## HOSTING: APP

-   <https://www.youtube.com/watch?v=uEVmD6n8Il0> 7 Ways to Deploy a Node.js App
-   <https://www.youtube.com/watch?v=l134cBAJCuc> Deploy full stack app to render.com
-   <https://cloud.google.com/functions>
-   <https://www.clever-cloud.com/>
-   <https://www.nodechef.com/>
-   <https://www.render.com/>
-   <https://scalingo.com/>
-   <https://platform.sh/>
-   <https://deplo.io/>

## UTILS: NPM

-   <https://github.com/es-tooling/module-replacements>
-   <https://github.com/jdalton/npm-patch-with-bundled>
-   <https://github.com/radarsu/types-package-json>
-   <https://github.com/stackblitz-labs/pkg.pr.new>
-   <https://github.com/davglass/license-checker>
-   <https://github.com/JS-DevTools/npm-publish>
-   <https://github.com/lukeed/resolve.exports>
-   <https://github.com/lirantal/lockfile-lint>
-   <https://github.com/juliangruber/npm-diff>
-   <https://github.com/stijnvanhulle/rustraf>
-   <https://github.com/bcomnes/npm-run-all2>
-   <https://github.com/styfle/packagephobia>
-   <https://github.com/ds300/patch-package>
-   <https://github.com/microlinkhq/tinyrun>
-   <https://github.com/privatenumber/link>
-   <https://github.com/tmcdos/custompatch>
-   <https://github.com/RetireJS/retire.js>
-   <https://github.com/npmx-dev/npmx.dev>
-   <https://github.com/megahertz/howfat>
-   <https://github.com/sindresorhus/np>
-   <https://github.com/amio/npm-why>
-   <https://github.com/ranyitz/qnm>
-   <https://github.com/antfu/taze>
-   <https://github.com/sxzz/verkit>

## UTILS: DEVTOOLS

-   <https://pkg.vc/>
-   <https://github.com/e18e/cli>
-   <https://github.com/sgb-io/fta>
-   <https://github.com/yunabe/tslab>
-   <https://github.com/Qard/onchange>
-   <https://github.com/typicode/pinst>
-   <https://github.com/pionxzh/wakaru>
-   <https://github.com/harthur/replace>
-   <https://github.com/Anxhul10/dag-rs>
-   <https://github.com/volarjs/volar.js>
-   <https://github.com/commitizen/cz-cli>
-   <https://github.com/ast-grep/ast-grep>
-   <https://github.com/vercel-labs/deepsec>
-   <https://github.com/davidmarkclements/0x>
-   <https://github.com/webpro-nl/unbarrelify>
-   <https://github.com/mysticatea/npm-run-all>
-   <https://github.com/e18e/module-replacements>
-   <https://github.com/rodrigopivi/tslab-widgets>
-   <https://github.com/sverweij/dependency-cruiser>
-   <https://github.com/antfu/node-modules-inspector>
-   <https://github.com/dependents/node-dependency-tree>
-   <https://github.com/christopherthielen/check-peer-dependencies>

## UTILS: STATIC ANALYSIS

-   <https://github.com/likec4/likec4>
-   <https://github.com/webpro-nl/knip>
-   <https://github.com/fallow-rs/fallow>
-   <https://github.com/chenglou/freerange>
-   <https://github.com/vercel-labs/konsistent>
-   <https://github.com/LukasNiessen/ArchUnitTS>
-   <https://github.com/kucherenko/jscpd>

## UTILS: SECURITY

-   <https://github.com/DNSZLSK/muad-dib>
-   <https://github.com/OWASP/cve-lite-cli>
-   <https://github.com/openai/codex-security>
-   <https://github.com/janbiasi/rollup-plugin-sbom>
-   <https://github.com/CycloneDX/cyclonedx-node-npm>

## UTILS: CLEAN / KILL

-   <https://github.com/isaacs/rimraf>
-   <https://github.com/voidcosmos/npkill>
-   <https://github.com/zrosenbauer/nuka-code>
-   <https://github.com/sindresorhus/trash-cli>
-   <https://github.com/sindresorhus/fkill-cli>
-   <https://github.com/tiaanduplessis/kill-port>

## UTILS: ALL

-   <https://github.com/animir/node-rate-limiter-flexible>
-   <https://github.com/jkup/source-map-stacktrace-tester>
-   <https://github.com/JakobJingleheimer/nodejs-loaders>
-   <https://github.com/mafintosh/why-is-node-running>
-   <https://github.com/node-loader/node-loader-core>
-   <https://github.com/sindresorhus/find-cache-dir>
-   <https://github.com/nodejs-mobile/nodejs-mobile>
-   <https://github.com/jkup/source-map-validator>
-   <https://github.com/anonrig/fast-querystring>
-   <https://github.com/stijnvanhulle/js-runtime>
-   <https://github.com/amplication/amplication>
-   <https://github.com/localtunnel/localtunnel>
-   <https://github.com/freeall/progress-stream>
-   <https://github.com/sindresorhus/nano-spawn>
-   <https://github.com/adisreyaj/cartella-web>
-   <https://github.com/sindresorhus/is-docker>
-   <https://github.com/sindresorhus/wsl-utils>
-   <https://github.com/coderhammer/backhooks>
-   <https://github.com/sultan99/sexy-require>
-   <https://github.com/infinyon/node-bindgen>
-   <https://github.com/privatenumber/tasuku>
-   <https://github.com/EvanZhouDev/donut-js>
-   <https://github.com/julien-R44/hot-hook>
-   <https://github.com/folke/ultra-runner>
-   <https://github.com/evanwashere/mitata>
-   <https://github.com/node-escpos/driver>
-   <https://github.com/enquirer/enquirer>
-   <https://github.com/node-usb/node-usb>
-   <https://github.com/depcheck/depcheck>
-   <https://github.com/foreversd/forever>
-   <https://github.com/nodejitsu/nexpect>
-   <https://github.com/SukkaW/nolyfill>
-   <https://github.com/zoontek/valienv>
-   <https://github.com/alallier/reload>
-   <https://github.com/typicode/husky>
-   <https://github.com/google/wireit>
-   <https://github.com/ranyitz/newsh>
-   <https://github.com/remy/nodemon>
-   <https://github.com/47ng/sceau>
-   <https://github.com/vercel/ncc>
-   <https://github.com/vercel/nft>
-   <https://github.com/nexe/nexe>
-   <https://github.com/sezna/nps>

## UTILS: ARRAY

-   <https://github.com/mljs/array>

## UTILS: LINK

-   <https://github.com/toss/es-git>
-   <https://github.com/apocas/dockerode>

## MONITORING / LOGGING / DEBUGGING / TRACING

-   <https://clinicjs.org/>
-   <http://pm2.keymetrics.io/>
-   <https://github.com/pinojs/pino>
-   <https://github.com/immobiliare/dats>
-   <https://github.com/loglayer/loglayer>
-   <https://github.com/Abdiev003/reqscope>
-   <https://github.com/vercel-labs/nostics>
-   <https://github.com/deathg0d/data-lineage>

## LIBS: ALL

-   <https://github.com/napi-rs/napi-rs>
-   <https://github.com/azz/pretty-quick>
-   <https://github.com/cjihrig/kubenode>
-   <https://github.com/clinicjs/node-clinic>
-   <https://github.com/theophilusx/ssh2-sftp-client>
-   <https://github.com/log4js-node/log4js-node>
-   <https://github.com/sindresorhus/got>
-   <https://github.com/ai/nanocolors>
-   <https://github.com/nodejs/undici>
-   <https://github.com/verdaccio/verdaccio>
-   <https://github.com/simonlast/node-persist>
-   <https://github.com/mcollina/on-exit-leak-free>
-   <https://github.com/bengl/array-buffer-detach>
-   <https://github.com/microlinkhq/metascraper>
-   <https://github.com/calipersjs/calipers>
-   <https://github.com/humanwhocodes/fsx>
-   <https://github.com/Unitech/pm2>
-   <https://github.com/eta-dev/eta>
-   <https://github.com/leeoniya/uluzzy>
-   <https://github.com/fromdeno/deno2node>

## LIBS: TESTING

-   <https://github.com/jestjs/jest>
-   <https://github.com/vitest-dev/vitest>
-   [Vitest](utils-vite.md/)
-   [Jest](utils-jest.md/)

## LIBS: VIDEO EDITING / AUDIO

-   <https://github.com/chatman-media/timeline-studio>
-   <https://github.com/AmitDigga/fabric-video-editor>
-   <https://github.com/Brooooooklyn/webcodecs-node>
-   <https://github.com/bilashcse/video-editor>
-   <https://github.com/ClipsAI/video-editor>
-   <https://github.com/Vanilagy/mediabunny>
-   <https://github.com/drawcall/FFAIVideo>
-   <https://github.com/mifi/lossless-cut>
-   <https://github.com/tnfe/FFCreator>
-   <https://github.com/timii/voidcut>
-   <https://github.com/etro-js/etro>
-   <https://github.com/mifi/editly>
-   <https://github.com/AniMathIO>
-   <https://github.com/vnve/vnve>

## LIBS: IMAGES / SVG / PNG / JPG

-   <https://github.com/lovell/sharp>
-   <https://github.com/thx/resvg-js>
-   <https://github.com/pmb0/express-sharp>
-   <https://github.com/kleisauke/wasm-vips>
-   <https://github.com/frinyvonnick/node-html-to-image>

## LIBS: DATA OBJECT / DATA TYPE / BUFFER

-   <https://github.com/node-formidable/formidable>
-   <https://github.com/RobinTail/express-zod-api>
-   <https://github.com/xdenser/node-struct>
-   <https://github.com/lostfictions/znv>

## LIBS: WORKER MULTI THREAD / PROCESS / EXECUTION

-   <https://github.com/breejs/bree>
-   <https://github.com/jofpin/turbit>
-   <https://github.com/microsoft/napajs>
-   <https://github.com/piscinajs/piscina>
-   <https://github.com/tinylibs/tinypool>
-   <https://github.com/sindresorhus/execa>
-   <https://github.com/bikeshaving/shovel>
-   <https://github.com/mcollina/everysync>
-   <https://github.com/wendelmax/tasklets>
-   <https://github.com/poolifier/poolifier>
-   <https://github.com/W4G1/multithreading>
-   <https://github.com/josdejong/workerpool>
-   <https://github.com/developit/web-worker>
-   <https://github.com/coopernurse/node-pool>
-   <https://github.com/faranalytics/socketnaut>
-   <https://github.com/shruthiakkal/multi-thread>
-   <https://github.com/tripolskypetr/worker-testbed>
-   <https://github.com/damiansire/web-worker-patterns>
-   <https://www.inngest.com/blog/node-worker-threads>
-   <https://www.jasnell.me/posts/green-threads-in-node>

## LIBS: UNIT TESTING

-   <https://github.com/japa>
-   <https://github.com/mswjs/msw>
-   <https://github.com/ladjs/supertest>
-   <https://github.com/humanwhocodes/mentoss>
-   <https://github.com/privatenumber/fs-fixture>
-   <https://github.com/stayradiated/test-fixture-factory>

## LIBS: REGEX / BLOG

-   <https://github.com/isaacs/node-glob>

## LIBS: HTTP / ALL

-   <https://github.com/sindresorhus/ky>
-   <https://github.com/L-Blondy/up-fetch>
-   <https://github.com/StopMakingThatBigFace/node-wreq>
-   <https://github.com/animir/node-rate-limiter-flexible>

## LIBS: HTTP / SSE / SERVER SENT EVENT

-   <https://github.com/Bewinxed/river.ts>
-   <https://github.com/adonisjs/transmit>
-   <https://github.com/MatthewWid/better-sse>
-   <https://github.com/sindresorhus/parse-sse>
-   <https://github.com/event-driven-io/emmett>
-   <https://github.com/max-mapper/mississippi>
-   <https://github.com/sindresorhus/get-stream>
-   <https://github.com/max-mapper/concat-stream>
-   <https://github.com/Azure/fetch-event-source>
-   <https://github.com/axios/axios/issues/5806>
-   <https://github.com/eventsource/eventsource>
-   <https://github.com/rexxars/eventsource-client>
-   <https://github.com/rexxars/eventsource-parser>
-   <https://medium.com/@david.richards.tech/sse-server-sent-events-using-a-post-request-without-eventsource-1c0bd6f14425>
-   <https://stackoverflow.com/questions/40385133/retrieve-data-from-a-readablestream-object>
-   <https://stackoverflow.com/questions/33141012/how-to-mock-streams-in-nodejs>

## LIBS: USB

-   <https://github.com/node-hid/node-hid>

## LIBS: FILES

-   <https://github.com/expressjs/multer>
-   <https://github.com/streamich/unionfs>
-   <https://github.com/duna-oss/flystorage>
-   <https://github.com/sindresorhus/chunk-data>
-   <https://github.com/googlicius/file-storage>
-   <https://github.com/sindresorhus/is-filesystem-case-sensitive>

## LIBS: DOM

-   <https://github.com/capricorn86/happy-dom>
-   <https://github.com/marko-js/writable-dom>
-   <https://github.com/webqit/realdom>
-   <https://github.com/fgnass/domino>

## LIBS: SERVERLESS

-   <https://github.com/openworkers>
-   <https://github.com/quirrel-dev/quirrel>

## LIBS: REQUEST

-   <https://github.com/axios/axios>
-   <https://github.com/unjs/ofetch>
-   <https://github.com/unjs/ohmyfetch>
-   <https://github.com/WebReflection/fetch>

## LIBS: QUEUE

-   <https://github.com/mcollina/fastq>
-   <https://github.com/luciopaiva/heapify>
-   <https://github.com/litepacks/workmatic>
-   <https://github.com/kibertoad/layered-loader>
-   <https://github.com/kibertoad/message-queue-toolkit>

## LIBS: JOB / SCHEDULER / SCHEDULING

-   <https://github.com/temporalio/samples-typescript>
-   <https://github.com/kibertoad/toad-scheduler>
-   <https://github.com/sidequestjs/sidequest>
-   <https://github.com/SGrondin/bottleneck>
-   <https://github.com/jakebailey/hereby>

## LIBS: CRON

-   <https://www.digitalocean.com/community/tutorials/nodejs-cron-jobs-by-examples>
-   <https://www.stackhero.io/en-fr/services/Node-js/documentations/Cron-jobs>
-   <https://docs.netlify.com/functions/scheduled-functions/>
-   <https://cronitor.io/guides/node-cron-jobs>
-   <https://github.com/vwedesam/Cron-to-human>
-   <https://github.com/P4sca1/cron-schedule>
-   <https://www.defer.run/blog/nodejs-cron>
-   <https://github.com/node-cron/node-cron>
-   <https://github.com/kelektiv/node-cron>
-   <https://github.com/cronhub/crontab>
-   <https://github.com/Hexagon/croner>
-   <https://vercel.com/docs/cron-jobs>
-   <https://github.com/nefe/one-cron>
-   <https://github.com/breejs/bree>

## LIBS: GPU

-   <https://github.com/rapidsai/node>
-   <https://github.com/gpujs/gpu.js>  

## LIBS: BULK

-   <https://github.com/vgpastor/batchactions>

## LIBS: TESTING

-   <https://github.com/avajs/ava>
-   <https://github.com/nock/nock>
-   <https://github.com/mswjs/msw>
-   <https://github.com/4lejandrito/fetchbook>
-   <https://github.com/bahmutov/start-server-and-test>

## LIBS: ENV

-   <https://github.com/af/envalid>
-   <https://github.com/KATT/envsafe>
-   <https://github.com/dotenvx/dotenvx>
-   <https://github.com/motdotla/dotenv>
-   <https://github.com/ekalinin/nodeenv>
-   <https://github.com/dmno-dev/varlock>
-   <https://github.com/inventage/envsubst>
-   <https://github.com/fastify/env-schema>
-   <https://github.com/motdotla/dotenv-expand>
-   <https://github.com/sindresorhus/environment>

## LIBS: AUTH / OIDC

-   <https://github.com/auth0/node-auth0>
-   <https://github.com/google/webauthndemo>
-   <https://github.com/lsagetlethias/charon>
-   <https://github.com/auth0/node-jsonwebtoken>
-   <https://github.com/MasterKale/SimpleWebAuthn>
-   <https://github.com/panva/node-oidc-provider>
-   <https://github.com/supertokens/supertokens-node>
-   <https://github.com/drudge/passport-facebook-token>
-   <https://github.com/timofei-iatsenko/keycloakify-starter>

## LIBS: PROMISE

-   <https://github.com/sindresorhus/p-debounce>

## LIBS: KEYS

-   <https://github.com/drudge/node-gpg>
-   <https://github.com/drudge/node-keychain>

## LIBS: CACHE

-   <https://github.com/node-cache-manager/node-cache-manager>
-   <https://github.com/szmarczak/cacheable-lookup>
-   <https://github.com/isaacs/node-lru-cache>
-   <https://github.com/Julien-R44/bentocache>
-   <https://github.com/Sampad6701/flux-cache>
-   <https://github.com/jaredwray/keyv>
-   <https://github.com/unjs/unstorage>
-   <https://github.com/npm/cacache>

## LIBS: AI

-   <https://github.com/mastra-ai/mastra>
-   <https://github.com/openai/openai-node>
-   <https://github.com/mishushakov/ai-fun>
-   <https://github.com/naptha/tesseract.js>
-   <https://github.com/frost-beta/node-mlx>

## LIBS: CROSS LANGUAGES

-   <https://github.com/platformatic/php-node>

## LIBS: BROKER / SUBSCRIPTION

-   <https://github.com/redis/ioredis>
-   <https://github.com/weyoss/redis-smq>
-   <https://github.com/valkey-io/iovalkey>
-   <https://github.com/apollographql/graphql-subscriptions>

## LIBS: DATABASE / DB: PRISMA

-   <https://gentools.io/prisma-schema-generator>
-   <https://medium.com/@nimisoere-lawson/structuring-prisma-express-projects-with-modular-generators-0ad614f44a1e>
-   <https://the-guild.dev/graphql/yoga-server/tutorial/basic/07-connecting-server-and-database>
-   <https://codepunkt.de/writing/blazing-fast-prisma-and-postgres-tests-in-vitest/>
-   <https://github.com/0x-negi/Headless-Extensible-Library-for-Models_HELM>
-   <https://github.com/Rates-and-Reservations/prisma-module-generator>
-   <https://github.com/codepunkt/vitest-environment-prisma-postgres>
-   <https://github.com/ArianaProjects/prisma-nestjs-crud-generator>
-   <https://github.com/arthurfiorette/prisma-json-types-generator>
-   <https://github.com/Cauen/prisma-generator-postgres-realtime>
-   <https://github.com/multipliedtwice/prisma-generator-express>
-   <https://github.com/BayBreezy/nitrojs-better-auth-prisma>
-   <https://github.com/deptyped/prisma-extension-pagination>
-   <https://github.com/MBrunoS/prisma-next-crud-generator>
-   <https://github.com/omar-dulaimi/prisma-zod-generator>
-   <https://github.com/mohammed-bahumaish/prisma-editor>
-   <https://github.com/catalinmiron/awesome-prisma>
-   <https://github.com/onozaty/prisma-schema-fixer>
-   <https://github.com/AhmedElywa/prisma-tools>
-   <https://github.com/nitzano/prisma-openapi>
-   <https://github.com/mgcrea/prisma-queue>
-   <https://github.com/Blysspeak/prada>
-   <https://github.com/prisma/prisma>
-   <https://github.com/prisma-utils>
-   <https://github.com/Uanela/arkos>

## LIBS: DATABASE / ORM

-   <https://github.com/Smef/vasta>
-   <https://github.com/remult/remult>
-   <https://github.com/prisma/prisma>
-   <https://github.com/marcj/deepkit>
-   <https://github.com/typeorm/typeorm>
-   <https://github.com/sequelize/sequelize>
-   <https://github.com/joist-orm/joist-orm>
-   <https://github.com/alfateam/orange-orm>
-   <https://github.com/rocicorp/drizzle-zero>
-   <https://github.com/drizzle-team/drizzle-orm>

## LIBS: DATABASE / DB

-   <https://github.com/knex/knex>
-   <https://github.com/koskimas/kysely>
-   <https://github.com/typeorm/typeorm>
-   <https://github.com/appy-one/acebase>
-   <https://github.com/ndaidong/flat-db>
-   <https://github.com/microlinkhq/keyvhq>
-   <https://github.com/bruin-data/ingestr>
-   <https://github.com/NeaByteLab/Jsonary>
-   <https://github.com/typegoose/typegoose>
-   <https://github.com/brianc/node-postgres>
-   <https://github.com/event-driven-io/Pongo>
-   <https://github.com/launchql/pgsql-parser>
-   <https://github.com/liberation-data/drivine>
-   <https://github.com/twinlogix/typettapsecur>
-   <https://github.com/w3tecch/typeorm-seeding>
-   <https://github.com/drizzle-team/drizzle-orm>
-   <https://github.com/drifting-in-space/driftdb>
-   <https://github.com/drudge/mongoose-timestamp>
-   <https://github.com/sql-formatter-org/sql-formatter>
-   <https://github.com/benjamin658/typeorm-cursor-pagination>
-   <https://github.com/IRCraziestTaxi/typeorm-linq-repository>

## LIBS: CLI / PROMPTS

-   <https://github.com/cacjs/cac>
-   <https://github.com/haltcase/run>
-   <https://github.com/dthree/vorpal>
-   <https://github.com/Schniz/cmd-ts>
-   <https://github.com/dahlia/optique>
-   <https://github.com/terkelg/prompts>
-   <https://github.com/jasonkuhrt/molt>
-   <https://github.com/vadimdemedes/ink>
-   <https://github.com/coder/ghostty-web>
-   <https://github.com/arcanis/clipanion>
-   <https://github.com/sindresorhus/meow>
-   <https://github.com/tunnckoCore/zodest>
-   <https://github.com/npkgz/cli-progress>
-   <https://github.com/vadimdemedes/pastel>
-   <https://github.com/ghostty-org/ghostty>
-   <https://github.com/bombshell-dev/clack>
-   <https://github.com/mattallty/Caporal.js>
-   <https://github.com/tinylibs/picospinner>
-   <https://github.com/SBoudrias/Inquirer.js>
-   <https://github.com/larswaechter/voici.js>
-   <https://github.com/visionmedia/node-progress>
-   <https://github.com/alexeyraspopov/picocolors>
-   <https://docs.npmjs.com/cli/ci.html>
-   <https://github.com/lirantal/nodejs-cli-apps-best-practices>
-   <https://michael-kuehnel.de/tooling/2018/03/22/helpers-and-tips-for-npm-run-scripts.html>
-   <https://github.com/wezterm/wezterm>
-   <https://github.com/bloomberg/stricli>

## LIBS: INSTALL / COMPILE

-   <https://github.com/vercel/pkg>
-   <https://github.com/vercel/ncc>
-   <https://github.com/vercel-labs/zero-native>
-   <https://github.com/electron/electron-packager>

## LIBS: GAME

-   <https://github.com/colyseus/colyseus>

## SERVER: PROXY

-   <https://github.com/apify/proxy-chain>
-   <http://github.com/vercel-labs/portless>
-   <https://github.com/laphilosophia/api-tape>
-   <https://github.com/chimurai/http-proxy-middleware>
-   <https://github.com/joeferner/node-http-mitm-proxy>

## SERVER: EXPRESS/ITTY

-   <https://github.com/seanpmaxwell/express5-typescript-template>
-   <https://github.com/express-rate-limit/express-rate-limit>
-   <https://github.com/inversify/inversify-express-utils>
-   <https://github.com/greenroach/express-ts-template>
-   <https://github.com/michaelcpuckett/express-worker>
-   <https://github.com/mucahitnezir/express-starter>
-   <https://github.com/berstend/tiny-request-router>
-   <https://github.com/kwhitley/itty-router-extras>
-   <https://github.com/YahooArchive/express-state>
-   <https://github.com/pcattori/hmr-from-scratch>
-   <https://github.com/dimdenGD/ultimate-express>
-   <https://github.com/tyrmoga/keyguard_express>
-   <https://github.com/justinfagnani/zipadee>
-   <https://github.com/kwhitley/itty-router>
-   <https://github.com/expressjs/multer>
-   <https://github.com/Xiphe/cachified>
-   <https://github.com/helmetjs/helmet>
-   <https://github.com/Uanela/arkos>
-   <https://github.com/tsedio/tsed>

## SERVER: PROCESS

-   <https://github.com/Unitech/pm2>
-   <https://github.com/litepacks/unitup>

## SERVER: INFRA

-   <https://github.com/itteco/graceful-cluster>
-   <https://github.com/louislam/node-cloudflared-tunnel>

## SERVER: EDGES

-   <https://github.com/kartikk221/hyper-express>
-   <https://github.com/rhinobase/hono-openapi>
-   <https://github.com/honojs/hono>

\## SERVER: ALL

-   <https://github.com/Rotorsoft/eventually-monorepo>
-   <https://github.com/differentialhq/differential>
-   <https://github.com/VilledeMontreal/workit>
-   <https://github.com/brightcove/hot-shots>
-   <https://github.com/typicode/json-server>
-   <https://github.com/restify/node-restify>
-   <https://github.com/paulmillr/chokidar>
-   <https://github.com/NeaByteLab/Deserve>
-   <https://github.com/fonoster/fonoster>
-   <https://github.com/Goldziher/spikard>
-   <https://github.com/encoredev/encore>
-   <https://github.com/ts-rest/ts-rest>
-   <https://github.com/elysiajs/elysia>
-   <https://github.com/fastify/fastify>
-   <https://github.com/vercel/og-image>
-   <https://github.com/mnfst/manifest>
-   <https://github.com/nitrojs/nitro>
-   <https://github.com/h3js/crossws>
-   <https://github.com/novuhq/novu>
-   <https://github.com/unjs/nitro>
-   <https://github.com/panva/jose>
-   <https://github.com/h3js/rou3>
-   <https://github.com/h3js/srvx>
-   <https://github.com/h3js/h3>

\## SERVER: RPC

-   <https://github.com/trpc/trpc>
-   <https://github.com/cloudflare/capnweb>
-   <https://github.com/capnproto/capnproto>
-   <https://github.com/maloguertin/msw-trpc>
-   <https://github.com/antfu-collective/birpc>
-   <https://github.com/Connectum-Framework/connectum>

## SERVER: RTC

-   <https://github.com/sinclairzx81/smoke>
-   <https://github.com/httptoolkit/mockrtc>

## SDK / WRAPPER

-   <https://github.com/damiansire/google-api-wrappers>

## FRAMEWORKS

-   <https://github.com/iii-hq/iii>
-   <https://github.com/hexojs/hexo>
-   <https://github.com/nestjs/nest>
-   <https://github.com/tsedio/tsed>
-   <https://github.com/nevr-ts/nevr>
-   <https://github.com/marcj/deepkit>
-   <https://github.com/strapi/strapi>
-   <https://github.com/remult/remult>
-   <https://github.com/rocicorp/mono>
-   <https://github.com/adonisjs/core>
-   <https://github.com/wasp-lang/wasp>
-   <https://github.com/lukeautry/tsoa>
-   <https://github.com/bluelibs/runner>
-   <https://github.com/riktaHQ/rikta.js>
-   <https://github.com/zone-eu/zone-mta>
-   <https://github.com/sindresorhus/got>
-   <https://github.com/OptimalBits/bull>
-   <https://github.com/bluelibs/bluelibs>
-   <https://github.com/directus/directus>
-   <https://github.com/balderdashy/sails>
-   <https://github.com/taskforcesh/bullmq>
-   <https://github.com/thomasbarkats/yasui>
-   <https://github.com/mikro-orm/mikro-orm>
-   <https://github.com/sequelize/sequelize>
-   <https://github.com/moleculerjs/moleculer>
-   <https://github.com/wundergraph/wundergraph>
-   <https://github.com/strongloop/loopback-next>
-   <https://github.com/serhiisol/node-decorators>
-   <https://github.com/deepkit/deepkit-framework>
-   <https://github.com/ujjwalguptaofficial/fortjs>
-   <https://github.com/differentialhq/differential>
-   <https://github.com/stratifyjs/core>
-   <https://github.com/cordiverse/cordis>

## ESM / MODULES

The ECMAScript modules (ES or ESM modules) have a standard TC39 function that was not existing prior to Node version 14. This feature can only be used starting from Node16 and can be very helpful to charge the JavaScript modules. Unlike CommonJS, ESM provides an asynchronous API for loading modules. one advantage is an improved syntax via the import and export instructions. To use ESM you can declare "type": "module" in your file package.json.

### LIB

-   <https://github.com/unjs/jiti>
-   <https://github.com/unjs/exsolve>
-   <https://github.com/esm-dev/esm.sh>
-   <https://github.com/bennycode/ts2esm>
-   <https://github.com/Borewit/load-esm>
-   <https://github.com/standard-things/esm>
-   <https://github.com/wooorm/npm-esm-vs-cjs>
-   <https://git.cryto.net/joepie91/fix-esm.git>

### NOTES

-   <https://gist.github.com/khalidx/1c670478427cc0691bda00a80208c8cc> node-typescript-esm.md
-   <https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c> node-pure-esm.md
-   <https://gist.github.com/wojtekmaj/17a0b0929c6e628c745ee889f1970bc2> esmOrCjs.js

### ARTICLES

-   <https://antfu.me/posts/move-on-to-esm-only>
-   <https://dmitripavlutin.com/ecmascript-modules-nodejs/>
-   <https://techsparx.com/nodejs/typescript/modules-01.html>
-   <https://blog.logrocket.com/commonjs-vs-es-modules-node-js/>
-   <https://www.typescriptlang.org/docs/handbook/esm-node.html>
-   <https://github.com/arethetypeswrong/arethetypeswrong.github.io>
-   <https://joyeecheung.github.io/blog/2024/03/18/require-esm-in-node-js/>
-   <https://leapcell.io/blog/modernizing-node-js-projects-with-es-modules>
-   <https://adamcoster.com/blog/commonjs-and-esm-importexport-compatibility-examples>
-   <https://blog.devgenius.io/compiling-from-typescript-with-js-extension-e2b6de3e6baf>
-   <https://joyeecheung.github.io/blog/2025/12/30/require-esm-in-node-js-implementers-tales/>
-   <https://stackoverflow.com/questions/33535879/how-to-run-typescript-files-from-command-line>
-   <https://itnext.io/great-import-schism-typescript-confusion-around-imports-explained-d512fc6769c2>
-   <https://siddsr0015.medium.com/javascript-modules-in-2025-esm-import-maps-best-practices-7b6996fa8ea3>
-   <https://lea.verou.me/blog/2020/07/import-non-esm-libraries-in-es-modules-with-client-side-vanilla-js/>

## NODE UPDATE WINDOWS

1.  download & install node : latest version from official website
2.  use npm-windows-upgrade to update npm

## NPM / PNPM

### Secure

-   <https://youtu.be/gwTQLZSIlsU>
-   <https://gist.github.com/mcollina/b294a6c39ee700d24073c0e5a4e93104>
-   npm install --ignore-scripts
-   pnpm/ncu minimumReleaseAge
-   pnpm blockExoticSubDeps
-   pnpm approveBuilds

### Helper

    npm list -g --depth 0 (list the global package installed)
    npx ... (run directly a global or local package from the node_modules)
    npx ngcc (example to run angular ngcc in an angular (v9) project)

    npm run command --configuration production (pass simple param to the npm command, the same with yarn)
    npm run command -- --configuration production (pass complex param to the npm command, the same with yarn)

### Clean

    # Clean node project before updgrade or reinstall
    # Command for Linux
    rm -rf package-lock.json
    rm -rf yarn.lock
    rm -rf node_modules

Or see for other OS [Utils-cmd](utils-cmd.md)

### Versions

-   package version has 3 parts - major.minor.patch
-   ^ = latest minor version will be installed
-   ~ = latest patch version will be installed

    npm outdated # check the dep to update  
    npm update # update all to the wanted  
    npm update mypackage1 # update one to the wanted  
    npm update mypackage1 mypackage2 # update many to the wanted  
    npm install mypackage1@latest # update one to the latest (major)  
    npx npm-check-updates -u # update all to the latest (major)
