Stubs are listings created by the Peels team on behalf of (usually) local government food scrap drop-off points. [Here’s an example](https://www.peels.app/listings/1qnk2kVXFNN0) of one.

They differ from normal listings in the following ways:

- Are not contactable
- Have a prominent “this is a stub” callout

Think of them like stubs on Wikipedia; they’re placeholders until someone else (hopefully an owner or authority) takes over. That’s why the language around stubs on Peels is about encouraging the owner of the place to take over the listing.

Stubs are designed to be helpful, not to simply populate the Peels map. So only add a stub if the location is permanent, the information is correct, there are external links, and you feel strongly that the owner or manager of the space would endorse the public coming over to drop scraps off uninvited. Think city-run food scrap drop-off points with an official website to link to.

## Stub ownership

To keep stub listings manageable, we maintain separate Peels accounts dedicated to separate parts of the world:

- Stubs Australia
- Stubs Europe
- Stubs USA
- Stubs Latin America

And so on. We might split listings into more granular area accounts (like states) if and when the listings get out of hand.

## Adding stubs

These stub accounts have `is_admin` column on the `profiles` table set to `TRUE`. That then exposes a stub setting on the ListingWrite component, which corresponds to a `is_stub` column on the `listings` table.

As mentioned up top, stubs are meant for community drop-off points. I suppose we could only show the stub setting on ListingWrite if the selected listing type is `community`, but maybe there’s a use case for stub business listings, too.

### How to add a stub

Check out other stubs on Peels, particularly around Chicago, USA, and Brisbane, Australia. Use those as reference.

Assuming you’re an admin, you can add a stub by adding a community listing and turning the aforementioned stub setting to `true`.


### In bulk

Please only bulk-add stubs in modest local area batches that are thematically related. Publish your first stub manually and make sure it includes all the relevant information links, avatar, and photos that you want to share across the other area stubs. Then follow these steps:

1. Export that new stub listing row from the Supabase `listings` table in the CSV format.
2. Open that CSV in a spreadsheet application of your choice.
3. Delete the `id`, `created_at`, and `slug` columns. Those will be added automatically when you import, later.
4. Create the appropriate amount of rows for the amount of new stub listings you want to add.
5. Copy the contents of the initial, manually populated, row (`owner_id`, `type` `description`, `photos`, etc) down to all the others.
6. Bring your new listing data in and make it fit the format of the remaining columns on each row (`name`, `location`, `latitude` and `longitude`). You can use the [CSV to PostGIS Geography Converter](https://github.com/dnywh/csv-to-postgis) to convert longitude and latitude coordinates to the PostGIS geography format (SRID 4326), which `location` expects. If that’s too had, just copy and paste the location data from your first listing and manually correct this for each listing on the frontend, later.
7. Once you’re happy with your new rows in your spreadsheet, delete the first one. Remember, that was the one we created manually and so it already exists on the database.
8. Export the spreadsheet as a CSV. Import that CSV into Supabase, in the `listings` table from step 1.
9. Check to see if all columns are filled.

## Limitations

Deleting a listing means that any media (avatar or photos) attached to it are also deleted. That’s problematic in the case that we delete one stub that shares media with other stubs. Please either help conditionally remove that deletion for stubs, or only delete stubs in bulk.