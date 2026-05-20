1	## File tree
2	
3	```
4	.agents/
5	.agents/skills/
6	.agents/skills/content-collections/
7	.agents/skills/content-collections/SKILL.md
8	.agents/skills/netlify-forms-tanstack/
9	.agents/skills/netlify-forms-tanstack/SKILL.md
10	.agents/skills/tanstack-start-api-routes/
11	.agents/skills/tanstack-start-api-routes/SKILL.md
12	.agents/skills/tanstack-start-identity/
13	.agents/skills/tanstack-start-identity/SKILL.md
14	.agents/skills/tanstack-start-loaders/
15	.agents/skills/tanstack-start-loaders/SKILL.md
16	.agents/skills/tanstack-start-project-setup/
17	.agents/skills/tanstack-start-project-setup/SKILL.md
18	.agents/skills/tanstack-start-routes/
19	.agents/skills/tanstack-start-routes/SKILL.md
20	.agents/skills/tanstack-start-server-functions/
21	.agents/skills/tanstack-start-server-functions/SKILL.md
22	.agents/skills/tanstack-start-typesafe-routing/
23	.agents/skills/tanstack-start-typesafe-routing/SKILL.md
24	.gitignore
25	AGENTS.md
26	netlify.toml
27	package-lock.json
28	package.json
29	public/
30	public/favicon.ico
31	public/tanstack-circle-logo.png
32	public/tanstack-word-logo-white.svg
33	src/
34	src/lib/
35	src/lib/ai-hook.ts
36	src/lib/weather-tools.ts
37	src/router.tsx
38	src/routes/
39	src/routes/__root.tsx
40	src/routes/api.chat.ts
41	src/routes/index.tsx
42	src/styles.css
43	tsconfig.json
44	vite.config.ts
45	```
46	
47	## package.json
48	
49	```json
50	{
51	  "name": "ai-chat",
52	  "private": true,
53	  "type": "module",
54	  "scripts": {
55	    "dev": "vite dev --port 3000",
56	    "build": "vite build"
57	  },
58	  "dependencies": {
59	    "@tailwindcss/vite": "4.2.2",
60	    "@tanstack/ai": "0.10.2",
61	    "@tanstack/ai-anthropic": "0.7.3",
62	    "@tanstack/ai-client": "0.7.9",
63	    "@tanstack/ai-gemini": "0.8.7",
64	    "@tanstack/ai-ollama": "0.6.5",
65	    "@tanstack/ai-openai": "0.7.4",
66	    "@tanstack/ai-react": "0.7.10",
67	    "@tanstack/react-devtools": "0.10.2",
68	    "@tanstack/react-router": "1.168.22",
69	    "@tanstack/react-router-devtools": "1.166.13",
70	    "@tanstack/react-start": "1.167.41",
71	    "@tanstack/react-store": "0.10.0",
72	    "@tanstack/router-plugin": "1.167.22",
73	    "@tanstack/store": "0.10.0",
74	    "highlight.js": "11.11.1",
75	    "lucide-react": "0.576.0",
76	    "react": "19.2.5",
77	    "react-dom": "19.2.5",
78	    "streamdown": "2.5.0",
79	    "tailwindcss": "4.2.2",
80	    "vite-tsconfig-paths": "6.1.1",
81	    "zod": "4.3.6"
82	  },
83	  "devDependencies": {
84	    "@netlify/vite-plugin-tanstack-start": "1.3.14",
85	    "@tailwindcss/vite": "4.2.2",
86	    "@tanstack/devtools-vite": "0.5.5",
87	    "@types/node": "22.19.19",
88	    "@types/react": "19.2.14",
89	    "@types/react-dom": "19.2.3",
90	    "@vitejs/plugin-react": "5.2.0",
91	    "lucide-react": "0.576.0",
92	    "tailwindcss": "4.2.2",
93	    "typescript": "5.9.3",
94	    "rimraf": "6.1.3",
95	    "vite": "7.3.3"
96	  }
97	}
98	
99	```
100	
101	## vite.config.ts
102	
103	```ts
104	import { defineConfig } from 'vite'
105	import { tanstackStart } from '@tanstack/react-start/plugin/vite'
106	import viteReact from '@vitejs/plugin-react'
107	import viteTsConfigPaths from 'vite-tsconfig-paths'
108	import tailwindcss from '@tailwindcss/vite'
109	import netlify from '@netlify/vite-plugin-tanstack-start'
110	
111	const config = defineConfig({
112	  plugins: [
113	    viteTsConfigPaths({
114	      projects: ['./tsconfig.json'],
115	    }),
116	    tailwindcss(),
117	    netlify(),
118	    tanstackStart(),
119	    viteReact(),
120	  ],
121	})
122	
123	export default config
124	
125	```
