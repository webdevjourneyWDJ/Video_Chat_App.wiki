```HTML
<section class="btn-group align-self-center" role="group" aria-label="Room Options">
                <button
                  class="btn btn-sm btn-outline-secondary"
                  title="Delete Room"
                >
                  trash
                </button>

                <router-link
                  class="btn btn-sm btn-outline-secondary"
                  title="Check In"
                  :to="/"
                >
                  user
                </router-link>

                <router-link
                  class="btn btn-sm btn-outline-secondary"
                  title="Chat"
                  :to="/"
                >
                  video
                </router-link>
              </section>
```