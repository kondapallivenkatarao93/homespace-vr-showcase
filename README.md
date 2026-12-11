# 🏡 HomeSpace VR

**A multiplayer VR home walkthrough for Meta Quest. Load houses from a database, walk through them at real scale and furnish them together, built in Unity with AI-assisted development.**

🎬 **Demo video:** *coming soon* · 🔒 **Source code is private.** Available to recruiters and hiring teams on request.

> 🛠️ Status: in development

![Demo GIF](Media/demo.gif)

## 📸 Screenshots
| | |
|---|---|
| ![House browser](Media/01-house-browser.jpg) | ![Walkthrough](Media/02-walkthrough.jpg) |
| ![Furniture placement](Media/03-furniture-placement.jpg) | ![Multiplayer](Media/04-multiplayer.jpg) |
| ![Dollhouse view](Media/05-dollhouse.jpg) | ![Time of day](Media/06-time-of-day.jpg) |

## 🎯 What it does
Choose a house from an online catalog and it streams into VR at 1:1 scale. Walk through it with a friend or an agent (with voice), place real furniture from a catalog, try different wall and floor materials and times of day, then save your design to the cloud.

## ✨ Features
- **House browser**: houses listed from the database (photo, size, rooms), streamed in at runtime with a loading progress bar
- **Real-scale walkthrough**: teleport, smooth locomotion and snap turn; doors and stairs
- **Furniture placement**: wrist-menu catalog by category, ghost preview, floor/wall snapping, grid toggle, rotate, collision check, undo; real-world sizes only
- **Multiplayer (2–4 users)**: avatars and voice chat, live-synced furniture with ownership lock while an item is held
- **Save and load layouts** to the cloud, with a running total price of the placed furniture
- **Realistic lighting on standalone Quest**: baked GI, reflection and light probes, HDR sky

### Extras
- **Dollhouse view**: a miniature house on a table; move items in the miniature and they move in the full-size house
- **Time-of-day slider** with lamps that switch on at night
- **Paint and floor configurator**
- **Measuring tape tool** (metric and imperial)
- **Guided tour mode**: an agent leads and can bring all visitors to their position
- **Mixed-reality mode (Quest 3)**: place catalog furniture in your real room with passthrough
- **AI interior assistant**: ask by voice for suggestions ("make this living room cozy, budget ₹50k") and it places items
- **VR snapshots**

## 🧰 Tech
| | |
|---|---|
| Engine | Unity 6 (URP) |
| Language | C# |
| XR | OpenXR, XR Interaction Toolkit, Meta XR features |
| Target | Meta Quest 3 / 3S (standalone) |
| Multiplayer | Photon Fusion 2 + Photon Voice |
| Backend | Supabase (Postgres, Storage, Auth) |
| Runtime content | Addressables (houses with baked lighting), glTFast (GLB furniture) |
| Architecture | *e.g. HouseCatalogService, HouseLoader, FurnitureCatalogService, FurnitureLoader, PlacementController, SnapSurface, LayoutService, NetworkFurniture, TourLeader, DollhouseMirror, TimeOfDay* |

## 🗄️ Data model
| Table | Key fields |
|---|---|
| `houses` | id, name, thumbnail_url, area_sqft, rooms, addressable_key, spawn_point |
| `furniture` | id, name, category, width/depth/height, price, thumbnail_url, glb_url |
| `layouts` | id, user_id, house_id, items (JSON: furniture_id, position, rotation, material), updated_at |

## 🌐 Networking design
- Each user owns their avatar; head and hands are synced with interpolation.
- Furniture items are network objects. Grabbing one requests ownership, so two users can't move the same item at once.
- The house choice and the time of day are shared room state, owned by the host (the agent in tour mode).
- *Add notes on late join, reconnects and what you tested.*

## ⚡ Quest performance
- Target 72–90 fps: baked lighting, LODs, ASTC textures, occlusion culling, fixed foveated rendering
- *Add your profiler numbers: draw calls, triangles, frame time*

## 🤖 AI Dev Log
How this project was built with AI tools: what I did, what the AI did, and how long it took.

| Feature | What I did | What AI did | Tools | Time |
|---|---|---|---|---|
| Project & XR setup | | | | |
| House scene & baked lighting | | | | |
| Supabase catalog & house streaming | | | | |
| Furniture loading (glTFast) | | | | |
| Placement & snapping | | | | |
| Save / load layouts | | | | |
| Photon multiplayer, avatars & voice | | | | |
| Dollhouse, time of day, materials | | | | |
| AI assistant / MR mode | | | | |
| Quest optimisation | | | | |
| **Total** | | | | |

### Workflow
*Describe your flow: how you broke tasks down for the AI, how you reviewed and fixed generated code, and what you changed by hand.*

## 📈 Challenges solved
- *e.g. Kept baked-lighting quality for houses streamed at runtime by …*
- *e.g. Prevented two users from grabbing the same furniture by …*
- *e.g. Held 72 fps on Quest 3 with a fully furnished house by …*

## 🔒 Code access
The source code is in a private repository. If you're reviewing my work for a role, email me and I'll give you temporary access or walk you through the code on a call.

## 👤 Author
**Venkata Rao Kondapalli**, Lead Unity / XR Developer
[LinkedIn](https://www.linkedin.com/in/venkata-rao-kondapalli-xr/) · [Portfolio](https://venkataraokondapalli.site/) · [Showreel](https://www.youtube.com/watch?v=7GNfRNjVZsM) · [GitHub](https://github.com/kondapallivenkatarao93) · kondapallivenkatarao93@gmail.com
