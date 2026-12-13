# Legible

[![Legible demo video](https://img.youtube.com/vi/FmQnL2u06YQ/maxresdefault.jpg)](https://www.youtube.com/watch?v=FmQnL2u06YQ)

**[Watch the demo video](https://www.youtube.com/watch?v=FmQnL2u06YQ)**

**Your store has two kinds of visitors now: people and AI agents. Legible shows you how both of them see your store, fixes the page for both, and proves each fix before it goes live.**

## The problem

Whop tells a creator *where* buyers leave, not *why*. And more and more buyers aren't people at all: AI agents now browse store pages, compare plans and fetch checkout links for the people they work for. A page can confuse both kinds of visitor in different ways, and nobody measures both.

## What Legible does

1. **Measures people.** For any store page, we predict where an average viewer's eye is likely to go (Foveacast) and the predicted brain response of an average viewer as they scroll (TRIBE v2).
2. **Measures agents.** AI shoppers do real buying tasks on the store, through the browser and through the Whop MCP.
3. **Fixes the page, and proves it.** The loop writes one small, visible text fix and keeps it only if an A/B test with AI shoppers proves it.
4. **Ships it, with an undo.** The store owner clicks **Accept changes** and the fix goes live on their whop.site page. **Undo** and **Revert to** are one click each.
5. **Makes the store agent-ready.** Every Whop store gets its own Whop MCP, so an agent can find plans and get a checkout in a couple of calls.
6. **Lets the agent pay with Bilt.** The member's Bilt points and Bilt Cash come off the price, with an overdraft check first.

## Built with

- **Bilt:** built on the Bilt API (Bilt Checkout and the Bilt Member MCP) for paying with points and Bilt Cash.
- **Whop:** a Whop MCP for every Whop store.
- **Netlify:** hosts all of it: every Whop MCP server, our website and the live demo.
- **String:** our AI agents browse stores with String.
