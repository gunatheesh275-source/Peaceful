FTC GLORY update
- Changed visible website branding from JXE to FTC across HTML pages.
- Updated user-facing app labels and newly generated coupon prefix to FTC.
- Added a first-visit Telegram community gate for https://t.me/FTCGamerCommunity.
- Visitors can open the channel and then continue; a one-year cookie remembers the choice.
- The gate prompts users to visit the channel but does not verify membership.
- Internal JXE-prefixed Python module/function names remain unchanged to preserve imports and runtime compatibility.

OB56 update
- Updated ReleaseVersion headers and fallbacks from OB55 to OB56 across app.py, br_engine.py, and guest_generator.py.
- Updated Free Fire Global app version to 1.135.1 (versionCode 2019121489), Free Fire MAX / IND to 2.135.1 (versionCode 2019118643), and remote/client version fallback to 1.135.3.
- Fixed dynamic version propagation in match startup packets, clan requests, and regional login Host headers.
