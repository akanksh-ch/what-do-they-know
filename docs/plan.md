# Initial plan

## User interface

Inspiration is taken from [Drunken Goddess Reflux](https://store.steampowered.com/app/4150720/Drunken_Goddess_Reflux/). Where the user plays with an 3D avatar in front of them which plays the role of the antagnoist or NPC in this game.

## Technologies/Frameworks used

### LLM API

This project plans to use the free tier of the [Gemini Developer API](https://aistudio.google.com/docs/pricing) for the core functionality of this game.

### Retrieval Augment Generation (RAG)

This project has decided to use [Neon](https://neon.com/) for its *vector* database as it comes with a generous free tier to work with.

As the LLM API offers embedding and retrieval (within free tiers), we will go ahead with that.

Alternatives to this decision were:

- [fastembed](https://pypi.org/project/fastembed/)
- [Voyage AI](https://docs.voyageai.com/docs/pricing)

Alternative solutions would also include platforms such as [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) which provide an [embeddings](https://developers.cloudflare.com/workers/) and [LLM API](https://developers.cloudflare.com/workers-ai/platform/pricing/) which provides 10,000 *Neurons* per day. Neurons as a unit is a bit vague so we're going with Gemini as the developer already has experience with it.

### Backend

The project currently goes with [Cloudflare workers](https://www.cloudflare.com/products/workers/) as the current design requires the backend to only do the retrieval and LLM API calls.

Alternatives to this decision were:

- [Google Cloud run](https://cloud.google.com/run)
- [Supabase Edge functions](https://supabase.com/docs/guides/functions)
- [Vercel functions](https://vercel.com/docs/functions)

Supabase projects get deactivated after a while of inactivity so it gets disqualified.

The programming language to be used will be Typescript, refer [docs](https://developers.cloudflare.com/workers/languages/typescript/).

Typescript comes with type safety and is well supported as the [docs](https://developers.cloudflare.com/workers/languages/typescript/) say (accessed December 19th 2026).

### Authentication

Neon comes with [Neon Auth](https://neon.com/docs/auth/overview) which is a convinient integration for now.


### Company privacy policies 

##### Meta privacy policy

Latest version: https://mbasic.facebook.com/privacy/policy/printable/version/26776488768644674/

How to find it:
   1. Visit https://www.facebook.com/privacy/policy/
   2. Click on **View printable version**

The ID in the URL changes whenever Meta publishes a new version.

**Note**

Meta picks the policy variant by IP. This one is the UK version of the privacy policy.


### Calling the APIs

I'm going to use `client.chat.completions.create` and `client.embeddings.create` with the OpenAI python package and have separate `.env` and `.env.local` files for the base url and model names. This will also change the embeddings dimension for which will be done manually.

It's **3072** by default for Gemini embedding models and **1024** for Qwen3-embedding 0.6b.
