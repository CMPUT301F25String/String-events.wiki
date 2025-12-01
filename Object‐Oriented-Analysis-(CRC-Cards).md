<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: Entrant</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Join or leave an event waitlist</li>
        <li>Specify event tags that are relevant</li>
        <li>Use an event filter to search for events by tags</li>
        <li>Use a QR code scanner to access event details</li>
        <li>Be removed by administrator if necessary</li>
        <li>Be chosen to participate via lottery</li>
        <li>Provide and update personal profile information</li>
        <li>View available events created by organizers</li>
        <li>Maintain a list of current and previous registered events</li>
        <li>Receive notifications about events</li>
        <li>Accept or decline lottery invitations</li>
        <li>Delete profile when no longer using the app</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Event</li>
        <li>Organizer</li>
        <li>Administrator</li>
        <li>QRCodeScanner</li>
        <li>EventTag</li>
        <li>EventFilter</li>
        <li>Lottery</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: QRCodeScanner</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Be used by entrants, organizers, and administrator to scan event QR codes</li>
        <li>Route the scanner user to the event details screen</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Event</li>
        <li>Entrant</li>
        <li>Organizer</li>
        <li>Administrator</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: Notification</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Represent an alert to an entrant about an event</li>
        <li>Be sent by organizers to chosen, cancelled, or waitlisted entrants</li>
        <li>Be viewable by administrator</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Event</li>
        <li>Entrant</li>
        <li>Organizer</li>
        <li>Administrator</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: Organizer</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Create and update events</li>
        <li>Use a QR code scanner to access event details</li>
        <li>Be removed by administrator if necessary</li>
        <li>Delete their own events</li>
        <li>Access the waitlist and lists of chosen, cancelled, and final entrants</li>
        <li>Run the lottery draw to pick entrants</li>
        <li>View lists of chosen, cancelled, and final entrants</li>
        <li>Send notifications to selected, cancelled, or all entrants</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Event</li>
        <li>Entrant</li>
        <li>Administrator</li>
        <li>QRCodeScanner</li>
        <li>Lottery</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: Administrator</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Represent the overarching entity that manages all app users</li>
        <li>Use a QR code scanner to access event details</li>
        <li>View events, profiles, and images created/uploaded by entrants and organizers</li>
        <li>View logs of all notifications sent by organizers</li>
        <li>Remove events, profiles, and images that are inappropriate</li>
        <li>Remove organizers that violate app policy</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Organizer</li>
        <li>Entrant</li>
        <li>Event</li>
        <li>QRCodeScanner</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: Event</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Be created and updated by an organizer</li>
        <li>Be viewable by administrator and the creating organizer</li>
        <li>Be removed by administrator if necessary</li>
        <li>Be grouped by common event tags</li>
        <li>Be filtered by an event filter</li>
        <li>Generate a QR code representing event description and poster</li>
        <li>Serve as the destination of QR code scans</li>
        <li>Store event details and track status</li>
        <li>Allow entrants to join the waitlist</li>
        <li>Maintain waitlist and lists of chosen, cancelled, and final entrants</li>
        <li>Be used by the lottery to select chosen entrants</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Organizer</li>
        <li>Entrant</li>
        <li>Administrator</li>
        <li>QRCodeScanner</li>
        <li>Lottery</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: EventTag</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Represent a specific entrant interest</li>
        <li>Represent an event’s topic</li>
        <li>Be selectable by entrants for filtering</li>
        <li>Hold a list of events that include the tag</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Entrant</li>
        <li>Event</li>
        <li>EventFilter</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: EventFilter</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Use selected event tags to find matching events</li>
        <li>Return only events that fit the given tags</li>
        <li>Be used by entrants to see relevant events</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Entrant</li>
        <li>Event</li>
        <li>EventTag</li>
      </ul>
    </td>
  </tr>
</table>

<table border="1" cellpadding="6" cellspacing="0">
  <tr><th colspan="2">Class: Lottery</th></tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Be used by organizers to randomly select entrants from an event’s waitlist</li>
        <li>Send the list of chosen entrants to the event</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Entrant</li>
        <li>Event</li>
        <li>Organizer</li>
      </ul>
    </td>
  </tr>
</table>
