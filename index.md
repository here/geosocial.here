
Geosocial Examples

## IndieWeb

https://aaronparecki.com/gps/
 - [Overland](https://overland.p3k.app/) - Overland is an open source GPS tracker for iPhone. It logs your location in the background and sends it to a server of your choosing. It keeps saving data while you're offline and sends it later in batches.
 - [Compass](https://github.com/aaronpk/Compass) - Compass is a GPS tracking server that stores data in flat files.  Database and API in Laravel for storing GeoJson and providing related services.

## ActivityStreams

### ActivityStreams - Vocabulary

 - [location](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-location)
 - [Extensibility](https://www.w3.org/TR/activitystreams-core/#extensibility)

## ATproto

### ATproto - Lexicons

 - [community.lexicon.location](https://lexicon.garden/browse?prefix=community.lexicon.location)
    - community.lexicon.location.address
    - community.lexicon.location.fsq
    - community.lexicon.location.geo
    - community.lexicon.location.hthree
 - [org.atgeo](https://atgeo.org/place/)
 - specs/lexicon/[union](https://github.com/bluesky-social/atproto-website/blob/main/src/app/[locale]/specs/lexicon/en.mdx#union) - Lexicon Type
   - Lexicon Type - Unions represent that multiple possible types could be present at this location in the schema. The references follow the same syntax as ref, allowing references to both global or local schema definitions.
 - community.lexicon.meta.links
   - [RFC: community.lexicon.meta.links, typed links from a record to the rest of the web](https://discourse.atmosphere.community/t/rfc-community-lexicon-meta-links-typed-links-from-a-record-to-the-rest-of-the-web/1459)

### ATproto - Usage
 - [beaconbits.app](https://www.beaconbits.app/)
    - Place checkins
    - lexicon.community events in map view.
 - sebastian.eurosky.social
    - [flashes.blue](http://flashes.blue/) - media locations
    - [skeetsapp.com](https://www.skeetsapp.com/) - skeet locations
 - [places.eurosky.tech](https://places.eurosky.tech/) - Place lookup
 - atgeo.org
    - org.atgeo.place
    - org.atgeo.getTiles, getPlace, describeService, describeTileset

### ATproto - Discussion
 - 2026-11-11 - [Should calendar apps share a space type?](https://discourse.atmosphere.community/t/should-calendar-apps-share-a-space-type/1445)
 - 2026-10-21
    - [Check-ins and photo locations](https://discourse.atmosphere.community/t/check-ins-and-photo-locations-a-draft-place-pin-record-a-new-eurosky-place-service/1363): a draft “place pin” record + a new Eurosky place service
- 2026-10-18 - [Extending Lexicons: sidecar records patterns and typed extensions](https://discourse.atmosphere.community/t/extending-lexicons-sidecar-records-patterns-and-typed-extensions/1353)
- 2024-10 - [Lexicons, Pinned Posts, and Interoperability](https://atproto.com/blog/pinned-posts) - A discussion of lexicons, schema extensions, and lessons learned from the pinned posts feature collision.
- 2023 - Extensions field in records for third-party usage [#1889](https://github.com/bluesky-social/atproto/discussions/1889)

## Schema.org

...

## Independent

 - [Trawelling](https://traewelling.de) - Transit segment checkins