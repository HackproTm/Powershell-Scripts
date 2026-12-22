alias update-apt='sudo apt update && sudo apt upgrade'

alias repos='cd ~/repos'
alias g='git'
alias ga='g add .'
alias gf='g fetch --prune'
alias gp='g pull'
alias gpu='g push'
alias gst='g status'
alias gfp='gf && gp'

# Add, Commit & Push all changes
function gacp() {
  commit_message="${1}"

  ga
  gcm "${commit_message}"
  gpu
}

function gcb {
  branch_name="${1}"

  [[ -n "${branch_name}" ]] && g checkout "${branch_name}"
}

function gclean() {
  local upstream_name missing_branches branch worktree_path worktree_status
  local main_entry main_worktree_path current_path
  local failed=0

  gf || return
  upstream_name=$(gun)
  if [[ -z "${upstream_name}" ]]; then
    printf 'No origin or upstream remote found.\n' >&2
    return 1
  fi

  if ! main_entry=$(g worktree list --porcelain); then
    printf 'Could not determine the main worktree.\n' >&2
    return 1
  fi
  main_entry="${main_entry%%$'\n'*}"
  main_worktree_path="${main_entry#worktree }"
  if [[ "${main_entry}" != "worktree "* || "${main_worktree_path}" == \"* || \
        ! -d "${main_worktree_path}" ]]; then
    printf 'Invalid main worktree path.\n' >&2
    return 1
  fi

  missing_branches=$(g for-each-ref \
    --format="%(if:equals=${upstream_name})%(upstream:remotename)%(then)%(if:equals=[gone])%(upstream:track)%(then)%(refname:short)%(end)%(end)" \
    refs/heads/) || return

  while IFS= read -r branch; do
    [[ -z "${branch}" ]] && continue
    worktree_path=$(g for-each-ref --format='%(worktreepath)' "refs/heads/${branch}") || {
      failed=1
      continue
    }
    if [[ -n "${worktree_path}" ]]; then
      if [[ "${worktree_path}" == "${main_worktree_path}" ]]; then
        printf 'Cannot remove the main worktree for branch %s; skipping.\n' "${branch}" >&2
        failed=1
        continue
      fi
      if ! worktree_status=$(g -C "${worktree_path}" status --porcelain \
        --untracked-files=all --ignored=matching); then
        printf 'Could not inspect worktree for branch %s; skipping.\n' "${branch}" >&2
        failed=1
        continue
      fi
      if [[ -n "${worktree_status}" ]]; then
        printf 'Worktree for branch %s contains changes or untracked/ignored files; skipping.\n' \
          "${branch}" >&2
        failed=1
        continue
      fi
      current_path=$(pwd -P) || return
      if [[ "${current_path}" == "${worktree_path}" || \
            "${current_path}" == "${worktree_path}/"* ]]; then
        cd -- "${main_worktree_path}" || {
          printf 'Could not move to the main worktree; skipping branch %s.\n' "${branch}" >&2
          failed=1
          continue
        }
        printf 'Moved to main worktree %s\n' "${main_worktree_path}"
      fi
      printf 'Detaching worktree %s from %s\n' "${worktree_path}" "${branch}"
      if ! g -C "${worktree_path}" switch --detach; then
        printf 'Could not detach worktree for branch %s; skipping deletion.\n' "${branch}" >&2
        failed=1
        continue
      fi
      if ! g worktree remove -- "${worktree_path}"; then
        printf 'Could not remove worktree for branch %s; skipping deletion.\n' "${branch}" >&2
        failed=1
        continue
      fi
      printf 'Removed worktree %s\n' "${worktree_path}"
    fi
    g branch -D -- "${branch}" || failed=1
  done <<< "${missing_branches}"
  return "${failed}"
}

function gcm {
  commit_message="${1:-Update branch}"

  g commit -a -m "${commit_message}"
}

# Get default branch name
function gdb() {
  upstream_name=$(gun)
  g remote show "${upstream_name}" | awk '/HEAD branch/ {print $NF}'
}

# Create a new branch
function gnb() {
  branch_name="${1}"

  upstream_name=$(gun)
  g checkout -b "${branch_name}"
  g push --set-upstream "${upstream_name}" "${branch_name}"
}

# Get the upstream name used in the repository
function gun {
  g remote | grep -E -o '(upstream|origin)' | tail -1
}

# List Local branches
function llb {
  local upstream_name
  upstream_name=$(gun)
  if [[ -z "${upstream_name}" ]]; then
    printf 'No origin or upstream remote found.\n' >&2
    return 1
  fi
  g for-each-ref \
    --format="%(if:equals=${upstream_name})%(upstream:remotename)%(then)%(refname:short)%(end)" \
    refs/heads/ | sed '/^$/d'
}

# List Remote branches
function lrb {
  upstream_name=$(gun)
  g branch -r | sed "s/${upstream_name}\///g" | awk '{print $1}'
}

# List files that contains some text in current path
function lfwt {
  text_to_find="${1}"

  [[ -n "${text_to_find}" ]] && grep -Ril "${text_to_find}" .
}

