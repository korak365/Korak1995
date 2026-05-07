# Viral Hook Library Scraper

The Viral Hook Library Scraper collects viral TikTok or Instagram Reels captions to provide content creators with insights into the types of hooks that perform well.

## Features:
- Collects captions, likes, and shares from TikTok/Reels posts.
- Matches keywords in captions to help creators focus on specific hooks.
- Exports results in a structured format for analysis or reuse.

## Inputs:
- `platformUrls`: URLs from TikTok or Instagram Reels to scrape.
- `maxRequestsPerRun`: The maximum number of posts to scrape per session.
- `keywords`: Filter captions using specified keywords.

## Outputs:
- `platform`: The social media platform (e.g., TikTok, Instagram).
- `url`: The URL of the scraped post.
- `caption`: The caption text associated with the post.
- `likes` and `shares`: Popularity metrics (if available).
- `keywordsMatched`: List of keywords that matched in the caption.

## Use Cases:
1. Analyze recent trends in short-form video content captions.
2. Build a library of hook templates for creating viral content.
3. Discover trending content ideas for creators and brands.

---
