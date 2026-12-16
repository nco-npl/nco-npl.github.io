# Analytics setup and reports

The resource page loads Google Analytics 4 property `G-5C2E4G68KK` and Microsoft Clarity project `yp7eypvakd` directly. The Google value starts with `G-`, so it is a GA4 measurement ID, not a Google Tag Manager container ID (which starts with `GTM-`).

## Center bookmarks

Bookmark the deployed resource page with a `center` query parameter. Use a stable, URL-safe center code, with no personal information. For example:

```text
https://YOUR-SITE-URL/?center=khadwa_bangai
```

The page records that value as `center_id` and also records a display name as `center_name`. `khadwa_bangai` is currently mapped to `Khadwa Bangai CLC`; other codes are used as their own display names. If the site is hosted below a path, keep that path before `?center=`, such as `https://YOUR-SITE-URL/edtech/?center=khadwa_bangai`.

## Events sent

| Event | When it fires | Useful fields |
| --- | --- | --- |
| `resource_library_view` | Resource page loads | `center_id`, `center_name` |
| `resource_tab_view` | A resource tab is selected | `resource_collection`, center fields |
| `resource_click` | A resource card is clicked, including PDFs | `resource_title`, `resource_url`, `resource_collection`, `resource_category`, `resource_type`, center fields |
| `video_select` | A playlist video is selected | `video_title`, `video_id`, `competency_number`, `playlist_index`, center fields |
| `video_start` | Video playback starts | `video_title`, `video_id`, `competency_number`, `playlist_index`, center fields |
| `video_progress` | Playback reaches 25%, 50%, or 75% | `progress_percent`, video fields, `playlist_index`, center fields |
| `video_complete` | Video playback ends | Video fields, `playlist_index`, center fields |

GA4 also receives its automatic `page_view` event. Video tracking measures playback in the embedded player on this page; it cannot count views made later on YouTube or elsewhere.

## Check reports in Google Analytics

1. In GA4, open **Reports → Realtime** while visiting the bookmarked page. Confirm `resource_library_view` and `page_view`; click a tab, a resource, and play a video to generate the other events.
2. Open **Admin → Data display → Custom definitions → Create custom dimensions**. Register the event-scoped parameters you want to report on: `center_id`, `center_name`, `resource_title`, `resource_url`, `resource_collection`, `resource_category`, `resource_type`, `video_title`, `video_id`, `competency_number`, `playlist_index`, and `progress_percent`. Custom definitions only apply to data collected after registration and may take 24–48 hours to appear in reports.
3. For a link ranking, open **Explore → Free form**. Add `Event name`, `Center ID`, `Resource title`, and optionally `Resource URL` as dimensions; use **Event count** as the metric. Filter `Event name` to exactly `resource_click`, then sort descending by Event count. Use `Center ID` to compare centers or add it as a row above `Resource title`.
4. For video reporting, use the same exploration with `Event name`, `Center ID`, `Video title`, and `Progress percent`; filter to `video_start`, `video_progress`, or `video_complete`. `video_start` is the count of playback starts from this page.

## Check sessions in Microsoft Clarity

1. Open the Clarity project with ID `yp7eypvakd` and go to **Recordings** or **Dashboard**.
2. Under **Filters → Custom tags**, filter by `center_id` and select the center code. The page also sends a `center_name` tag and sets resource or video details on the relevant session event.
3. Open a matching recording to inspect the `resource_tab_view`, `resource_click`, and video events in its event timeline. Use Clarity's click heatmaps to see where users click visually; use GA4's `resource_click` event for ranked resource titles and counts.

Clarity may take around 30 minutes to 2 hours to make a newly seen custom tag available in its filters. Both tools require the deployed page to load successfully and analytics to be allowed by the visitor's browser or network.
