# Stat0R installation on Mac

If `npm install` keeps loading or shows `ETIMEDOUT`, it is usually a network/download issue or an old lock file trying to download packages from a private cache.

Use these commands from inside the `stat0r` folder:

```bash
rm -rf node_modules
npm cache verify
npm config set registry https://registry.npmjs.org/
npm install --no-audit --no-fund
npm run dev
```

Then open:

```txt
http://localhost:5173/
```

If it still fails, try a different network/hotspot because npm downloads packages from the internet.
