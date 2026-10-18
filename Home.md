![SDRCC — ships, aircraft and satellites](https://raw.githubusercontent.com/EyeVisionsNL/SDRCC/main/images/sdrcc-banner.webp)

# 📡 SDRCC — SDR Control Center

**Listen · Decode · Analyze · Share**
## 📡 Welcome to SDRCC — Your Flexible SDR Ground Station

**🚢 Ships · ✈️ Aircraft · 🛰️ Satellites · 📻 Radio**

*One control center. Multiple receivers. A whole world of radio signals.*

What started as an experiment with a couple of RTL-SDR receivers has grown into **SDRCC — SDR Control Center**, an open-source ground station that brings radio reception, maritime traffic, aircraft tracking and satellite missions together in one dashboard.

Ever wondered which ship you're hearing on marine VHF? Or wanted to receive satellite images while keeping an eye on aircraft and vessels around you?

That's exactly what SDRCC is built for!

### 🚢 Already have AIS? Give that spare SDR something to do!

You may already have **AIS-catcher** running, with a second RTL-SDR available. Or perhaps you mainly want ship tracking and marine radio, without aircraft tracking, satellite missions or the complete SDRCC ground station.

**[AIS-ATIS Bridge](https://github.com/EyeVisionsNL/AIS-ATIS-Bridge)** is a separate, lightweight marine-focused project that works alongside an existing AIS-catcher setup. It keeps AIS reception running on its current receiver and uses a second SDR for marine VHF and ATIS decoding — no full SDRCC installation required.

- Keep your current AIS-catcher setup.
- Use a spare RTL-SDR to listen to or scan selected marine channels and decode validated ATIS identities.
- Compare ATIS with live AIS vessel data to show the possible speaker.
- Use live browser audio, Smart Gain and replay for up to four recent transmissions.

**Choose AIS-ATIS Bridge** when you mainly want to identify ships heard on marine VHF. **Choose SDRCC** when you want radio, AIS, aircraft and satellite reception in one control center.

➡️ **[Explore AIS-ATIS Bridge — features and installation](https://github.com/EyeVisionsNL/AIS-ATIS-Bridge)**


### 🌍 What can SDRCC do?

- **🚢 Marine Traffic — AIS meets ATIS:** Track vessels on a live AIS map, listen to marine VHF communications, decode ATIS identities and match validated transmissions with AIS vessel information. Where available, discover the possible transmitting vessel, including its photograph and photographer credits. Replay or save recent transmissions.

- **✈️ Air Traffic — ADS-B and Airband:** Follow aircraft, monitor aviation radio channels and bring aircraft tracking and voice reception together.

- **🛰️ Satellite Missions:** Plan satellite passes, automate compatible reception missions, receive METEOR weather satellite imagery and work with ISS voice and SSTV missions. SDRCC takes care of mission scheduling and receiver allocation.

- **📻 Radio Receiver:** Tune frequencies from your browser, listen to live audio and explore the spectrum and waterfall. Adjustable gain, squelch, filters and reception modes give you control over the signals.

- **🧠 Flexible Receiver Management:** Share multiple RTL-SDR receivers between different services. SDRCC manages reservations, temporary handovers and restoration, so you don't have to juggle USB receivers manually.

- **📱 SDRCC Android:** Take your station with you! Access mobile-friendly views, live maritime traffic, AIS maps, available map overlays and selected station controls.

### ⚓ Built for curious radio enthusiasts

SDRCC connects established open-source SDR tools rather than reinventing everything. Optional AIS-Catcher integrations can also add Rotterdam Rijnmond VTS sectors, tide information, water levels and wind data.

You remain in control of your own receivers, antennas and Linux-based station. No cloud service is required for the core system.

Whether you're following ships on the Nieuwe Waterweg, listening to air traffic or waiting for the next weather satellite pass, **SDRCC brings it all together**.

### 📖 Explore the Wiki

New to SDRCC? Start with installation and receiver configuration. Already running your station? Explore Marine Traffic, radio reception, satellite missions and the mobile app.

This Wiki guides you through setting up, understanding and enjoying your own flexible ground station.

**Welcome aboard — and happy listening! 📡🚢🛰️**

## 🧭 Start here

| Guide | What you will do |
| --- | --- |
| [[Installation]] | Install SDRCC on Ubuntu and open the dashboard |
| [[First steps]] | Set up receiver bindings and check your station |
| [[Marine and ATIS]] | Listen to marine traffic, match vessels and replay recordings |
| [[Radio and aircraft]] | Use the Radio Receiver, Airband and ADS-B |
| [[Satellite missions]] | Plan passes and find reception results |
| [[Android companion]] | Connect your phone, configure map plugins and update the app |
| [[Updates and troubleshooting]] | Update SDRCC and investigate common problems |

**New installation?** Follow Installation → First steps → the reception guide you need.

## 🖥️ One station, several views

SDRCC runs on your Ubuntu computer. The desktop dashboard provides configuration, receiver management and mission planning. The optional Android companion connects to that same station for viewing, listening and selected controls.

![SDRCC Radio View](https://raw.githubusercontent.com/EyeVisionsNL/SDRCC/main/images/radio-view.webp)

## 💬 Help shape the project

Found a bug? Include your version, what you expected, what happened and the steps to reproduce it. Have an idea? Explain what it would help you do at your station.

[Discussions](https://github.com/EyeVisionsNL/SDRCC/discussions) · [Issues](https://github.com/EyeVisionsNL/SDRCC/issues) · [Project README](https://github.com/EyeVisionsNL/SDRCC)

---

These guides describe the stable SDRCC v0.67.0 / Android v2.0.0 user interface and use the project screenshots from 14 October 2026. Development changes are tested on develop before reaching main.
