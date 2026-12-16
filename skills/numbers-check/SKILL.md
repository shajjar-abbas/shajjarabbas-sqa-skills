---
name: numbers-check
description: Audit every number an app shows (KPI cards, counts, badges, percentages, chart totals, "x of y") against the list beside it, the page it links to and the database, and report each mismatch with its cause. Use when asked to verify a dashboard, check data accuracy, find count mismatches, or after any change to queries, filters or reports.
---

# Numbers check

Every number on a screen is a claim about a set of records. A mismatch means two parts of the
app define that set differently. Find the two definitions.

## 1. Inventory

For each screen list every number: stat cards, tab and chip counts, badges, "Showing x of y",
percentages and rings, chart bars and tooltips, totals rows, export row counts, numbers in
emails and notifications.

For each one write down what a user would assume it counts, from its label and position.

## 2. Compare each number three ways

1. **Beside it:** the list or table on the same screen. Count the rows (all pages).
2. **Across pages:** the same figure on other screens (dashboard card vs list page total vs
   report vs export).
3. **At the source:** a database query written from the label's plain meaning, when you have
   read access.

Then change the state and compare again: apply each filter, a search, each tab, each date range,
and a different role or organisation.

## 3. The usual causes

Check for each of these deliberately:

- **Date scope:** the card covers today while the list shows all dates, or the reverse; a
  default range on one page and none on another; calendar year vs last 12 months.
- **Time zone:** "today" computed in UTC on the server and in local time in the browser.
- **Status definition:** "late", "active", "open" meaning different things on two screens.
- **Unit:** one number counts tasks while the tabs filter orders (or items vs groups).
- **Excluded rows:** archived, deleted, inactive, invited-not-accepted, test or hidden records
  counted in one place and not the other.
- **Filters and search:** applied to the list but not to the count, or the reverse.
- **Pagination:** a count of the current page instead of the total; a list that stops at a row
  limit (commonly 1,000) while the count does not.
- **Aggregation:** a percentage averaged per day shown next to totals summed over all days;
  rounding each part before adding.
- **Duplicates:** joins that multiply rows.
- **Staleness:** cached or scheduled figures next to live lists.
- **Permissions:** the count includes rows the viewer cannot see in the list.

## 4. Decide: bug, or two honest measures

It is a bug when the label, position or link tells the user the two numbers are the same thing.
It is an observation when the two are clearly labelled as different measures. Say which, and why.

## 5. Report

A table with one row per number:

| Screen | Number (label) | Shows | List / other page | Database | Match | Cause |

Then, for each mismatch: the exact differing condition, the state in which it shows, how it was
confirmed (on screen, database, code), and the smallest fix (change the query, or change the
label).

End with the numbers that could not be verified and why.

## Tips

- Use data where the two definitions give different answers: old records, archived items, a
  record on the boundary of a date range. With fresh, tidy data everything matches.
- When you can read the code, compare the two queries directly; one shared function used by
  both the count and the list is the durable fix.
