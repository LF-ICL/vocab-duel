# Vocab Duel

Two-player real-time vocab race. Cloudflare Worker + Durable Object (one per room), static front end.

    npm i -g wrangler        # or use npx wrangler
    wrangler login
    wrangler dev             # test locally at http://localhost:8787
    wrangler deploy          # live at https://vocab-duel.<your-subdomain>.workers.dev

Edit src/words.js to change the word list. Tweak ROUNDS / MS at the top of src/index.js.
